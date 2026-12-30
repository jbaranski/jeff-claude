---
name: jeff-skill-golang-project
description: Go standards — idiomatic Go, wrapped errors, small consumer-side interfaces, table-driven tests with 80% coverage, golangci-lint v2, Makefile gate — plus on-demand references for setup, linting, CI and AWS Lambda. Use whenever writing, changing, testing or reviewing Go, and when creating or configuring a project.
---

# Go

## Code

- Wrap errors with context (`fmt.Errorf("processing %s: %w", path, err)`); never discard one with `_`. No `panic` in library code.
- Define interfaces where they are consumed, only once a second implementation or a test needs one, and no larger than that consumer needs.
- Every goroutine has a clear way to stop. The sender closes the channel. I/O and long-running work take a `context.Context`.
- `crypto/rand`, never `math/rand`, for anything security-relevant.
- Prefer the standard library. Add a dependency only for complex, well-solved problems (AWS SDK, gRPC) or industry-standard protocols (Prometheus, OpenTelemetry). Dependabot updates them, not ad-hoc `go get -u`.

## Project rules

1. **Go modules**, idiomatic Go and Effective Go.
2. **golangci-lint v2 only**, with `version: '2'` in `.golangci.yml`.
3. **Formatting runs through `golangci-lint fmt`** (gofmt + goimports configured as formatters) — no separate goimports
   install.
4. **Tests**: built-in `go test`, files alongside code (`handler.go` → `handler_test.go`), table-driven, run with
   `-race`, **80%+ coverage**. Every exported function or method has a `Test<Name>`.
5. **Use the Makefile targets**, not ad-hoc commands. Run `make check` (format check, lint, coverage gate, `govulncheck`) before calling
   work done; it reports and fails, it never rewrites — `make fmt` rewrites.
6. **CI** follows `jeff-skill-github-actions`.
7. Never commit `vendor/` unless specifically required.
8. **Look versions up** with the commands in [references/setup.md](references/setup.md); never guess them.

## Layout

Applications put `main` packages under `cmd/<appname>/main.go` and private code under `internal/`; libraries keep their
packages at the root. Every project has `go.mod`, `go.sum`, `.golangci.yml`, `Makefile`, `README.md`, and
`.github/workflows/<project>-ci.yml` at the module root.

- `cmd/` - Main applications for this project
- `internal/` - Private application and library code (cannot be imported by other projects)
- `pkg/` - Library code that's ok to use by external applications (optional, use sparingly)

## References (read on demand)

| Read                                                           | When                                                                       |
| -------------------------------------------------------------- | -------------------------------------------------------------------------- |
| [references/setup.md](references/setup.md)                     | Installing Go, golangci-lint or bc; creating a new project; `.gitignore`   |
| [references/golangci-config.md](references/golangci-config.md) | Writing or changing `.golangci.yml`, or migrating a v1 config              |
| [references/makefile.md](references/makefile.md)               | Creating or changing the `Makefile` (test, coverage gate, lint, fmt, deps) |
| [references/github-actions.md](references/github-actions.md)   | Creating or changing the CI workflow                                       |
| [references/aws-lambda.md](references/aws-lambda.md)           | Writing or reviewing Lambda code                                           |
