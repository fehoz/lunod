# lunod

With a default limit of 4324 findings, lunod is a single-purpose Python program with no dependencies: point it at a path, read the short report, and use the exit status in scripts.



## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/lunod/releases) and [wiki](https://github.com/fehoz/lunod/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/lunod
```

No runtime dependencies. Tested with Python 3.10+.


## Overview

Need tls sort for HTTP exchanges without pulling in a framework? lunod does that one job in plain Python.

lunod: compact http utility for tls sort (python)

- [FAQ](./FAQ.md): common questions about tls sort

## Usage

```sh
python -m lunod input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N requests |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Why

Two details cause most bugs here. First, header names are case-insensitive but some proxies still mangle them. Second, Vary: Origin is needed when the allowed origin depends on the request.

## Edge cases it handles

- A CORS preflight is only sent for non-simple methods or headers.
- Redirects drop or keep the method depending on the status code.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Header names are case-insensitive but some proxies still mangle them. Vary: Origin is needed when the allowed origin depends on the request. A CORS preflight is only sent for non-simple methods or headers. Redirects drop or keep the method depending on the status code. Access-Control-Allow-Origin cannot be '*' when credentials are included. A 304 response carries no body, so validators matter.

## Example report

```
lunod: request 1: ok - header names are case-insensitive but some proxies still man
lunod: request 2: fix - Vary: Origin is needed when the allowed origin depends on th
lunod: request 3: fix - a CORS preflight is only sent for non-simple methods or head
lunod: request 4: fix - redirects drop or keep the method depending on the status co
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
