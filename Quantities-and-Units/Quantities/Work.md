# Work

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Work is a measure of energy transfer that occurs when an object is moved over a distance by an external force.

**SI unit:** `J`

### Practical use

Use `Work` for energy transfer through force and distance.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Work / Length` | `Force` |
| `Work / Time` | `Power` |

### Defined units

**Unit type:** `WorkUnit`

**Base unit:** `BaseUnit` (`J`; joule)

**SI base unit:** `SIBaseUnit` (`kg·m²·s⁻²`; kilogram meter squared per second squared)

Composite factories: `CreateFrom(MassUnit, LengthUnit, TimeUnit)`, `CreateFrom(ForceUnit, LengthUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Btu` | `BTU` | British thermal unit | yes | alias |
| `Btu` | `Btu` | British thermal unit | yes |  |
| `Calorie` | `cal` | calorie | yes |  |
| `ElectronVolt` | `eV` | electronvolt | yes |  |
| `Erg` | `erg` | erg | no |  |
| `Foe` | `B` | bethe | no | alias |
| `Foe` | `foe` | foe | no |  |
| `FootPound` | `ft·lbf` | foot-pound | no |  |
| `Joule` | `J` | joule | yes |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
