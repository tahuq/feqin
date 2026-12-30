# nixaf

nixaf checks log files for time guard problems and prints a short, stable report you can diff in CI.

nixaf: compact log utility for time guard (python)


## Links

- [Releases](https://github.com/tahuq/feqin/releases) and [wiki](https://github.com/tahuq/feqin/wiki)

## Why

Two details cause most bugs here. First, time zones are often implied rather than written. Second, log rotation can split one event across two files.

## Install

```sh
pip install git+https://github.com/tahuq/feqin
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m nixaf input.log
```

Or from code:

```python
from main import run

status = run(["--report", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N lines |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- ANSI colour codes end up in files when a TTY is detected wrongly.
- Timestamps come in several formats in the same file once services are mixed.
- Multi-line stack traces break line-oriented tools.

## FAQ

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Time zones are often implied rather than written. Log rotation can split one event across two files. ANSI colour codes end up in files when a TTY is detected wrongly. Timestamps come in several formats in the same file once services are mixed. Multi-line stack traces break line-oriented tools. Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Example report

```
nixaf: line 1: fix - time zones are often implied rather than written
nixaf: line 2: ok - log rotation can split one event across two files
nixaf: line 3: fix - ANSI colour codes end up in files when a TTY is detected wro
nixaf: line 4: ok - timestamps come in several formats in the same file once ser
nixaf: line 5: fix - multi-line stack traces break line-oriented tools
nixaf: line 6: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
