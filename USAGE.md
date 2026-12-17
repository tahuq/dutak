# Using dutak

This usage guide shows how to run dutak on image metadata, from a one-off date trace check to a step in a CI job.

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
