# VolumeConcentration

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Volume concentration is a measure of the volume of a constituent (solute) divided by the total volume of the mixture (solution).

**SI unit:** `m³·m⁻³`

### Practical use

Use `VolumeConcentration` for volume fractions and mixture composition.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `VolumeConcentration * Volume` | `Volume` |

### Defined units

**Unit type:** `VolumeConcentrationUnit`

**Base unit:** `BaseUnit` (`m³·m⁻³`; cubic meter per cubic meter)

**SI base unit:** `SIBaseUnit` (`m³·m⁻³`; cubic meter per cubic meter)

Composite factories: `CreateFrom(VolumeUnit, VolumeUnit)`, `CreateFrom(VolumeUnit, LengthUnit)`, `CreateFrom(LengthUnit, VolumeUnit)`, `CreateFrom(LengthUnit, LengthUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `PartsPerBillion` | `ppb` | parts per billion | no |  |
| `PartsPerMillion` | `ppm` | parts per million | no |  |
| `PartsPerTrillion` | `ppt` | parts per trillion | no |  |
| `Percentage` | `%` | percentage | no |  |
| `Permille` | `‰` | permille | no |  |
| `Permyriad` | `‱` | permyriad | no |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
