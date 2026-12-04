# Repository Guidelines

SmartConfig snapshots Linux configuration files and restores them from a rescue shell. Before starting work, read the “Now” section of `docs/WORKLOG.md` and check the current scope in `MILESTONES.md`.

## Project Structure

Keep Cobra commands in `cmd/sc/` thin. Put snapshot storage and migrations in `internal/store/`, filesystem operations in `internal/fsutil/`, and validation rules in `internal/check/`. The `sc watch` subcommand uses `internal/watch/` and runs under `scripts/scd.service`. Packaging and rescue integration live in `scripts/`. The Python QEMU harness lives in `lab/`, with guest fixtures and incident definitions in `eval/`.

## Build and Development

Use Go 1.26.8 or later. The target is Ubuntu 24.04.

- `make build` produces the static Linux binary at `bin/sc`. Run `./bin/sc --help` to explore its commands.
- `make deb` builds the Debian package under `dist/`.
- `make fmt` checks Go formatting. Apply fixes with `gofmt -w <file.go>`. Run `make vet` for static analysis.

## Coding Conventions

Use gofmt’s tab indentation, lowercase package names, and mixed-case Go identifiers. Wrap errors with context so the CLI can print one clear line on stderr. Keep output readable on an 80-column rescue console. When restoring a file, write a temporary file in the same directory, preserve ownership and mode, sync it, then rename it over the destination.

## Testing

Cover each feature with a Go `TestXxx` function in a sibling `*_test.go` file. Set `SC_HOME` to `t.TempDir()` and use temporary configuration files. Run `make test` for the full Go suite or `go test ./internal/store` for storage changes. Run `make race` to check for data races. For harness changes, run `make lab-test` for Python unit tests and guest shell syntax checks.

## Commits and Pull Requests

Keep each commit focused on one logical change. Use a short, imperative subject with an area prefix, such as `docs: add three hands-on M6 rescue drills`. In the PR, explain the behavior change and list the checks run. Record the rationale, exact commands, results, and any testing gaps in `docs/CHANGE_AND_TEST_LOG.md`. Update `docs/WORKLOG.md` after each step.
