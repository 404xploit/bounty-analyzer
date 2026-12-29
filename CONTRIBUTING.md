# Contributing

Thanks for helping improve Bounty Analyzer.

## Before opening a change

- Check existing issues and pull requests for related work.
- Keep changes focused and explain the problem they solve.
- Never include real credentials, private program data, or customer information.
- Only add reconnaissance or testing workflows intended for explicitly authorized targets.

## Development

1. Fork the repository and create a descriptive branch.
2. Format Go code with `gofmt`.
3. Run `go test ./...` and `go vet ./...`.
4. Update documentation when CLI behavior or output changes.
5. Open a pull request with a clear summary, testing notes, and any limitations.

## Commit messages

Prefer short, imperative messages such as `fix: handle empty program names` or `docs: clarify output format`.
