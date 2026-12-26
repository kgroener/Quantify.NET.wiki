# Ratio

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

A ratio is a dimensionless quantity that expresses the relative size of two quantities, e.g. as a percentage or in parts per million. Dividing two quantities of the same type results in a Ratio, see ratios.

**SI unit:** `:1`

### Practical use

Use `Ratio` for dimensionless ratios, percentages, parts-per notation, and scaling.

### Arithmetic

Dividing two quantities of the same type produces a `Ratio`; multiplying or dividing a linear quantity by a ratio scales it while preserving the quantity unit. Reference-point quantities are excluded from ratio scaling.
See [Ratios](../Ratios) and [Arithmetic operations](../../Arithmetic-Operations) for the complete rules.

### Defined units

**Unit type:** `RatioUnit`

**Base unit:** `BaseUnit` (`:1`; to 1)

**SI base unit:** `SIBaseUnit` (`:1`; to 1)

Composite factories: `CreateFrom(TUnit, TUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `PartsPerBillion` | `ppb` | parts per billion | no |  |
| `PartsPerMillion` | `ppm` | parts per million | no |  |
| `PartsPerTrillion` | `ppt` | parts per trillion | no |  |
| `PerMille` | `‰` | per mille | no |  |
| `PerUnit` | `(empty)` | per unit | no |  |
| `PerUnit` | `pu` | per unit | no | alias |
| `Percent` | `%` | percent | no |  |
| `Permyriad` | `‱` | permyriad | no |  |
| `ToOne` | `:1` | to 1 | no |  |

`RatioUnit.PerUnit` has an empty canonical abbreviation and accepts empty-string parsing. `pu` and `per unit` are aliases; `RatioUnit.ToOne` uses `:1`.

### Non-standard behavior and API

A dimensionless quantity whose division of same-type quantities preserves both units in a composite ratio unit. `RatioUnit.PerUnit` has an empty canonical abbreviation; `pu` and `per unit` are aliases. Reference-point quantities are excluded from ratio scaling. See [Ratios](../Ratios).

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
