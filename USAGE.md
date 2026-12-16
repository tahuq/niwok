# Using niwok

This usage guide shows how to run niwok on image metadata, from a one-off lens lint check to a step in a CI job.

```sh
python -m niwok sample.exif
```

From code:

```python
from main import run

code = run(["--json", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N tags |
| `--stop` | halt after the first failing check |
