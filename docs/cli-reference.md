# CLI Reference

The current entry point exposes the following commands:

## Analyze

```text
bounty-analyzer analyze --program <name>
```

`--program` is required and identifies the program to analyze.

## Zombie reports

```text
bounty-analyzer zombie --days 60
```

`--days` sets the age threshold in days. The default is `60`.

## Duplicate detection

```text
bounty-analyzer dupes --keywords graphql,idor
```

`--keywords` is required and accepts a comma-separated list.

Run `bounty-analyzer <command> -h` for flags supported by the command's Go flag set. This reference describes the options currently declared in `main.go`; it does not promise behavior that has not yet been implemented.
