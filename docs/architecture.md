# Architecture

Bounty Analyzer is a Go command-line project organized around small command handlers and analysis functions.

## Current entry point

`main.go` parses the top-level command and delegates to the corresponding operation:

- `analyze` accepts a program identifier.
- `zombie` accepts an age threshold in days.
- `dupes` accepts comma-separated keywords.

The implementation functions are kept separate from argument parsing so they can be tested independently as the project grows.

## Design principles

- Keep command parsing thin and validate inputs before starting work.
- Make network access explicit and bounded.
- Keep output deterministic where practical.
- Separate collection, normalization, analysis, and presentation.
- Avoid storing secrets or raw sensitive response bodies by default.
