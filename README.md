# tuvor

tuvor exists because case clash on file paths kept going wrong in our scripts.

Case clash checks for file paths (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about case clash
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/tuvor/releases) and [wiki](https://github.com/tahuq/tuvor/wiki)

## Quick start

```sh
python -m tuvor sample.path
```

From code:

```python
from main import run

code = run(["--json", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: Windows accepts both slashes but some APIs only one. Example two: case-insensitive file systems make Readme.md and README.md collide.

## Setup

```sh
pip install git+https://github.com/tahuq/tuvor
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Path length limits differ between systems and APIs.
- Symlinks can make two different paths point to one file.
- Unicode file names may be stored in NFC or NFD depending on the OS.
- Reserved names like CON and NUL cannot be files on Windows.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Large inputs?**
It reads paths incrementally, so memory use stays low.

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Windows accepts both slashes but some APIs only one. Case-insensitive file systems make Readme.md and README.md collide. Path length limits differ between systems and APIs. Symlinks can make two different paths point to one file. Unicode file names may be stored in NFC or NFD depending on the OS. Reserved names like CON and NUL cannot be files on Windows.

## Example run

```
[OK] tuvor path=1 Windows accepts both slashes but some APIs only one
[FIXABLE] tuvor path=2 case-insensitive file systems make Readme.md and README.md c
[WARN] tuvor path=3 path length limits differ between systems and APIs
[OK] tuvor path=4 symlinks can make two different paths point to one file
[OK] tuvor path=5 Unicode file names may be stored in NFC or NFD depending on 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
