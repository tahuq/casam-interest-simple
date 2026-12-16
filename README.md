# casam-interest-simple

Use casam-interest-simple when you want interest simple on monetary amounts to fail loudly in CI instead of quietly in production.

Interest simple checks for monetary amounts (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about interest simple
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/casam-interest-simple/releases) and [wiki](https://github.com/tahuq/casam-interest-simple/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/casam-interest-simple
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m casam-interest-simple sample.money
```

From code:

```python
from main import run

code = run(["--json", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N amounts |

## The problem

Edge cases drive this project. Example one: rounding rules (half-even vs half-up) change totals. Example two: floating-point arithmetic cannot represent most decimal cents exactly.

## Checks

- A symbol like $ is shared by many currencies.
- Currencies have different minor units: JPY has none, KWD has three.
- ISO 4217 codes change when currencies are redenominated.

## Common questions

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads amounts incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Rounding rules (half-even vs half-up) change totals. Floating-point arithmetic cannot represent most decimal cents exactly. A symbol like $ is shared by many currencies. Currencies have different minor units: JPY has none, KWD has three. ISO 4217 codes change when currencies are redenominated. Splitting an amount three ways must place the leftover cent somewhere.

## Example run

```
[OK] casam-interest-simple amount=1 rounding rules (half-even vs half-up) change totals
[WARN] casam-interest-simple amount=2 floating-point arithmetic cannot represent most decimal cent
[FIXABLE] casam-interest-simple amount=3 a symbol like $ is shared by many currencies
[WARN] casam-interest-simple amount=4 currencies have different minor units: JPY has none, KWD has
[WARN] casam-interest-simple amount=5 ISO 4217 codes change when currencies are redenominated
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
