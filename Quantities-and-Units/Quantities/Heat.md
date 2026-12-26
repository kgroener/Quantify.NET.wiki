# Heat

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Heat is a form of energy that is transferred between systems or objects with different temperatures (or energy states) and is often referred to as thermal energy.

**SI unit:** `J`

### Practical use

Use `Heat` for thermal energy transfer and heating calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Heat / HeatCapacity` | `TemperatureDifference` |
| `Heat / TemperatureDifference` | `HeatCapacity` |
| `Heat / Time` | `Power` |

### Defined units

**Unit type:** `HeatUnit`

**Base unit:** `BaseUnit` (`J`; joule)

**SI base unit:** `SIBaseUnit` (`kg·m²·s⁻²`; kilogram meter squared per second squared)

Composite factories: `CreateFrom(MassUnit, LengthUnit, TimeUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Btu` | `BTU` | British thermal unit | yes | alias |
| `Btu` | `Btu` | British thermal unit | yes |  |
| `Calorie` | `cal` | calorie | yes |  |
| `Erg` | `erg` | erg | no |  |
| `Foe` | `B` | bethe | no | alias |
| `Foe` | `foe` | foe | no |  |
| `Joule` | `J` | joule | yes |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
