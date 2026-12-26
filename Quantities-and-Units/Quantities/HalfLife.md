# HalfLife

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Half-life is the time required for a quantity to reduce to half its initial value.

**SI unit:** `s`

### Practical use

Use `HalfLife` for radioactive decay and exponential decay calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

No additional cross-quantity operators are declared beyond the common generated operations.

### Defined units

**Unit type:** `HalfLifeUnit`

**Base unit:** `BaseUnit` (`s`; second)

**SI base unit:** `SIBaseUnit` (`s`; second)

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Century` | `century` | century | no |  |
| `Day` | `d` | day | no |  |
| `Decade` | `decade` | decade | no |  |
| `Fortnight` | `fn` | fortnight | no |  |
| `Hour` | `h` | hour | no |  |
| `Minute` | `m` | minute | no |  |
| `Minute` | `min` | minute | no | alias |
| `Month` | `mo` | month | no |  |
| `Second` | `s` | second | yes |  |
| `Week` | `wk` | week | no |  |
| `Year` | `yr` | year | no |  |

### Non-standard behavior and API

The `cs` abbreviation can also mean centisecond. Use `ParsingOptions` and `AmbiguousUnitResolver` to control which quantity is selected.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
