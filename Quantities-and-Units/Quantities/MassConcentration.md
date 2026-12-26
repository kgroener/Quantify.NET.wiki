# MassConcentration

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Mass concentration is the ratio of mass of a constituent to the total mass of a mixture.

**SI unit:** `kg/kg`

### Practical use

Use `MassConcentration` for mass fractions and mixture composition.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `MassConcentration * Mass` | `Mass` |

### Defined units

**Unit type:** `MassConcentrationUnit`

**Base unit:** `BaseUnit` (`kg·kg⁻¹`; kilogram per kilogram)

**SI base unit:** `SIBaseUnit` (`kg·kg⁻¹`; kilogram per kilogram)

Composite factories: `CreateFrom(MassUnit, MassUnit)`.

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
