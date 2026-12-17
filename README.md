# junec-index-map

junec-index-map grew out of a script I kept copying between projects to handle index map in SQL statements.

junec-index-map: compact sql utility for index map (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about index map
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/junec-index-map/releases) and [wiki](https://github.com/fehoz/junec-index-map/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: keywords are case-insensitive but identifiers may not be, and string literals may contain semicolons.

## Install

```sh
pip install git+https://github.com/fehoz/junec-index-map
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m junec-index-map input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N statements |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- Comments can hide parts of a statement from naive splitters.
- NULL comparisons need IS NULL, not =.
- A trailing semicolon is optional in some clients and required in others.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

It does not try to repair every malformed statement; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Keywords are case-insensitive but identifiers may not be. String literals may contain semicolons. Comments can hide parts of a statement from naive splitters. NULL comparisons need IS NULL, not =. A trailing semicolon is optional in some clients and required in others. Identifier quoting differs between dialects (double quotes, backticks, brackets).

## Example report

```
junec-index-map: statement 1: warn - keywords are case-insensitive but identifiers may not be
junec-index-map: statement 2: fix - string literals may contain semicolons
junec-index-map: statement 3: fix - comments can hide parts of a statement from naive splitters
junec-index-map: statement 4: fix - NULL comparisons need IS NULL, not =
junec-index-map: statement 5: fix - a trailing semicolon is optional in some clients and require
junec-index-map: statement 6: warn - identifier quoting differs between dialects (double quotes, 
junec-index-map: statement 7: warn - keywords are case-insensitive but identifiers may not be
junec-index-map: statement 8: warn - string literals may contain semicolons
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
