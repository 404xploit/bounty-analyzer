# Development

## Requirements

- Go 1.22 or a compatible newer toolchain.
- Git.

## Local checks

```bash
gofmt -w .
go test ./...
go vet ./...
go build ./...
```

Run formatting on changed Go files if formatting the entire repository is not appropriate.

## Suggested test coverage

- Missing and unknown top-level commands.
- Required flags omitted or supplied as whitespace.
- Invalid or non-positive day thresholds.
- Empty keyword elements and duplicate keywords.
- Stable output for equivalent inputs.
- Network failures, timeouts, and cancellation.

Tests should use fixtures or controlled local services; avoid depending on live third-party targets.
