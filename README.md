# luqix

luqix exists because discount chain on monetary amounts kept going wrong in our scripts.

Discount chain checks for monetary amounts (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about discount chain
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/luqix/releases) and [wiki](https://github.com/tahuq/luqix/wiki)

## The problem

Edge cases drive this project. Example one: floating-point arithmetic cannot represent most decimal cents exactly. Example two: a symbol like $ is shared by many currencies.

## Quick start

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

## Checks

- Rounding rules (half-even vs half-up) change totals.
- Splitting an amount three ways must place the leftover cent somewhere.
- Currencies have different minor units: JPY has none, KWD has three.

## Setup

```sh
pip install git+https://github.com/tahuq/luqix
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N amounts |
| `--from-stdin` | take input on standard input |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest amount that shows the problem.

## Reference

Floating-point arithmetic cannot represent most decimal cents exactly. A symbol like $ is shared by many currencies. Rounding rules (half-even vs half-up) change totals. Splitting an amount three ways must place the leftover cent somewhere. Currencies have different minor units: JPY has none, KWD has three. ISO 4217 codes change when currencies are redenominated.

## Example run

```
[OK] luqix amount=1 floating-point arithmetic cannot represent most decimal cent
[OK] luqix amount=2 a symbol like $ is shared by many currencies
[WARN] luqix amount=3 rounding rules (half-even vs half-up) change totals
[OK] luqix amount=4 splitting an amount three ways must place the leftover cent 
[FIXABLE] luqix amount=5 currencies have different minor units: JPY has none, KWD has
[FIXABLE] luqix amount=6 ISO 4217 codes change when currencies are redenominated
[FIXABLE] luqix amount=7 floating-point arithmetic cannot represent most decimal cent
[OK] luqix amount=8 a symbol like $ is shared by many currencies
[OK] luqix amount=9 rounding rules (half-even vs half-up) change totals
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
