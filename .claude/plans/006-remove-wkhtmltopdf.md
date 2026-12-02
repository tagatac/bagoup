# Remove the `--wkhtml` (wkhtmltopdf) option

## Context
`make test-exports` fails on the `--wkhtml` export: `/usr/local/bin/wkhtmltopdf` is an x86_64
binary and Rosetta isn't installed on this macOS 27 machine (`bad CPU type in executable`). The
afero upgrade (9c9026b) isn't involved. wkhtmltopdf support was already slated for deprecation, so
we're removing it now instead of fixing the environment. WeasyPrint becomes the only PDF backend.

The run also showed two small, unrelated bugs that made the failure confusing. They're fixed in a
separate commit (step B).

## A. Remove wkhtmltopdf

**Delete**
- `opsys/wkhtmltopdf.go`, `opsys/wkhtmltopdf_test.go`
- `opsys/templates/wkhtmltopdf_html.tmpl`. The `//go:embed templates/*` glob in `opsys/outfile.go` still matches `weasyprint_html.tmpl`.
- `opsys/pdfgen/` (whole package, including `mock_pdfgen/`)
- `example-exports/Darwin/messages-export-wkhtmltopdf/`, `example-exports/Linux/messages-export-wkhtmltopdf/`,
  and the stale top-level `example-exports/messages-export-wkhtmltopdf/`

**Edit**
- `internal/bagoup/options.go`: remove the `UseWkhtmltopdf` field and the `--wkhtml requires --pdf` check in `ValidateOptions`.
- `internal/bagoup/options_test.go`: remove the "use wkhtmltopdf without PDF output" case. If that leaves the error path untested, keep a case that still covers it.
- `internal/bagoup/write.go` (`writeChunk`, ~L84-93): if `OutputPDF`, always call `NewWeasyPrintFile`. Drop the `pdfgen` import.
- `internal/bagoup/write_test.go`: remove the `wkhtml` field, the "wkhtmltopdf export" case (~L213), and `UseWkhtmltopdf: tt.wkhtml` (~L710).
- `opsys/opsys.go`: remove `NewWkhtmltopdfFile` from the `OS` interface and drop the `pdfgen` import. Reword the
  `SetOpenFilesLimit` comment so it no longer cites wkhtmltopdf. The behavior stays, since it runs for all PDF exports.
- `opsys/outfile.go`: reword the `urlEscapeFilePath` comment (WeasyPrint `<img src>` still uses it). The behavior stays.
- Regenerate `opsys/mock_opsys/mock_opsys.go` with `make generate` (or `go generate ./opsys/...`).
- `go mod tidy` to drop `github.com/SebastiaanKlippert/go-wkhtmltopdf` from `go.mod`/`go.sum`.
- `Makefile` `example` target: remove the `--wkhtml` line.
- `scripts/test-exports.sh`: remove the `--wkhtml` bagoup run and `compare_pdf "messages-export-wkhtmltopdf/..."`.
- `.github/workflows/makefile.yaml`: remove both "Install wkhtmltopdf" steps (macOS and Linux).
- `README.md`: remove the `-w, --wkhtml` lines from the usage block.
- `example-exports/README.md`: remove the `messages-export-wkhtmltopdf` section.
- Leave `.claude/plans/00*.md` alone (historical).

## B. Separate small fixes (separate commit)
- `cmd/bagoup/main.go:42-48`: the `recover()` swallows panics, so bagoup exits 0 on fatal errors and
  `set -e` in `test-exports.sh` never fires. After logging, call `os.Exit(1)`. Also log non-`error` panic values (`fmt.Sprint(r)`).
- `internal/bagoup/bagoup.go:187-193` (`setupLogging` cleanup): only log "failed to close log file" when `err != nil`.
  Today it logs `ERROR ... err=<nil>` on every run.

## Verification
- `git grep -i wkhtml` returns only `.claude/plans/` hits.
- `go build ./... && make lint && make test` pass. Coverage stays complete (step A only removes code along with its tests).
- `make test-exports` ends with `==> All exports match`.
- `bin/bagoup --help` no longer lists `--wkhtml`. `bin/bagoup --wkhtml ...` fails with an unknown-flag error and exits non-zero (after step B).
