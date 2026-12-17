# dutak

Use dutak when you want date trace on image metadata to fail loudly in CI instead of quietly in production.

Date trace checks for image metadata (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about date trace
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/dutak/releases) and [wiki](https://github.com/tahuq/dutak/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/dutak
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m dutak sample.exif
```

From code:

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N tags |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |

## The problem

What goes wrong in practice: GPS coordinates in EXIF are rationals in degrees, minutes and seconds; and separately, XMP and IPTC can hold conflicting values for the same field.

## Checks

- Metadata can leak location and device details when images are shared.
- EXIF date-times have no time zone unless the offset tags are present.
- Resizing tools often drop metadata silently.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

GPS coordinates in EXIF are rationals in degrees, minutes and seconds. XMP and IPTC can hold conflicting values for the same field. Metadata can leak location and device details when images are shared. EXIF date-times have no time zone unless the offset tags are present. Resizing tools often drop metadata silently. EXIF orientation means stored pixels may be rotated relative to display.

## Example run

```
[WARN] dutak tag=1 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] dutak tag=2 XMP and IPTC can hold conflicting values for the same field
[OK] dutak tag=3 metadata can leak location and device details when images ar
[FIXABLE] dutak tag=4 EXIF date-times have no time zone unless the offset tags are
[OK] dutak tag=5 resizing tools often drop metadata silently
[OK] dutak tag=6 EXIF orientation means stored pixels may be rotated relative
[WARN] dutak tag=7 GPS coordinates in EXIF are rationals in degrees, minutes an
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
