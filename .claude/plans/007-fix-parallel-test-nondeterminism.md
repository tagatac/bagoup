# Make "writeChunk error is first" deterministic, and make runPool cancellation reliable

## Context

`TestExportChats/writeChunk_error_is_first` is flaky in CI. It was written for plan 003's design, which
had no cancellation: every job ran, and `firstErr` was collected from a results channel. It checks that
job 1's error is returned even though job 2 succeeds. Plan 004 (in #96) switched `runPool` to
`errgroup.WithContext` fail-fast, which made it a race whether job 2 starts before job 1's failure
cancels the context. On a 1-worker runner, job 2 never starts at all.

Separately, cancellation is weaker than plan 004 says. A worker that loops back after a failure sees
two ready cases, jobs still in `jobsCh` and `gCtx.Done()`, and `select` picks one at random. Workers
can keep starting chunks after a failure.

Decided with the user:
- Keep fail-fast.
- Raise the minimum worker count to 2.
- Order the test's two jobs explicitly so the run is deterministic.
- Add a context-priority check in the worker loop.

## Changes

### 1. Minimum of 2 workers ([export.go:63](internal/bagoup/export.go#L63))

```go
for range max(2, runtime.NumCPU()-1) {
```

- **2-core machines, including 2-vCPU CI runners:** they go from 1 worker to 2, so they get some
  parallelism for the first time.
- **1-core machines:** throughput stays about the same, because 2 subprocesses share the core. Peak
  memory is higher with two weasyprint processes. These machines are rare enough to accept that.
- **The test:** it needs at least 2 workers, and this guarantees that without a new config field.

### 2. Context-priority check ([export.go:65](internal/bagoup/export.go#L65))

```go
for {
    if gCtx.Err() != nil { // cancellation wins over remaining jobs
        return nil
    }
    select {
    ...
```

Keep `case <-gCtx.Done()` in the `select`, because it wakes idle workers. This check isn't tested by
behavior: that would need a third job and a timing margin, which we chose not to add. It is covered
by line: in the success path, the worker that finishes the last job loops back and leaves through this check.

### 3. Order the test's jobs ([export_test.go:391-424](internal/bagoup/export_test.go#L391-L424))

- In `setupMocks` for "writeChunk error is first", create `job2Flushed := make(chan struct{})`. Add a
  comment saying the test relies on `runPool` always having at least 2 workers.
- Job 2's `Flush` uses `.DoAndReturn(func() error { close(job2Flushed); return nil })`.
- Job 1's `Flush` uses `.DoAndReturn(...)`, which does
  `select { case <-job2Flushed: case <-time.After(5 * time.Second): return errors.New("timed out waiting for job 2") }`
  and then returns `errors.New("error from job 1")`.
- Leave the existing `InOrder` chains and `GetOpenFilesLimit().AnyTimes()` as they are. Add the `"time"` import.

Why it's deterministic:
- The channel is FIFO and there are always at least 2 workers. Worker A takes job 1 and blocks in
  `Flush` until job 2 has flushed, so job 2 must be taken by another worker. Any extra workers wait
  idle until cancellation.
- Job 2 makes all its expected calls (`Create`, `NewTxtOutFile`, `Stage`, `Flush`) before job 1 can fail.
- Job 1 then fails, `g.Wait()` returns its error, and worker B, idle with an empty channel, exits on cancellation.
- No sleeps. The 5-second timeout only turns a broken handoff into a quick, readable failure instead of a hang.

## Verification

- `go test -race -count=500 -run 'TestExportChats/writeChunk_error_is_first' ./internal/bagoup/`: no failures.
- `go test -race ./...` passes.
- `go test -coverprofile` on `./internal/bagoup/`: `runPool` stays at 100%.
