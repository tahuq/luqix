# Using luqix

This usage guide shows how to run luqix on monetary amounts, from a one-off discount chain check to a step in a CI job.

```sh
python -m luqix sample.money
```

From code:

```python
from main import run

code = run(["--stop", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N amounts |
| `--from-stdin` | take input on standard input |
