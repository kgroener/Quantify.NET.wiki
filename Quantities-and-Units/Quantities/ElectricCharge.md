# ElectricCharge

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Electric charge is a physical property of matter that causes it to experience a force when placed in an electromagnetic field

**SI unit:** `C`

### Practical use

Use `ElectricCharge` for electrostatics, particles, and charge-based calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `ElectricCharge * ElectricFieldStrength` | `Force` |
| `ElectricCharge * ElectricPotential` | `Energy` |
| `ElectricCharge * ElectricPotentialDifference` | `Energy` |
| `ElectricCharge * Length` | `ElectricDipoleMoment` |
| `ElectricFieldStrength * ElectricCharge` | `Force` |
| `ElectricPotential * ElectricCharge` | `Energy` |
| `ElectricPotentialDifference * ElectricCharge` | `Energy` |
| `Length * ElectricCharge` | `ElectricDipoleMoment` |
| `ElectricCharge / Area` | `ElectricDisplacementField` |
| `ElectricCharge / Capacitance` | `ElectricPotential` |
| `ElectricCharge / ElectricChargeDensity` | `Volume` |
| `ElectricCharge / ElectricCurrent` | `Time` |
| `ElectricCharge / ElectricDisplacementField` | `Area` |
| `ElectricCharge / ElectricPotentialDifference` | `Capacitance` |
| `ElectricCharge / Time` | `ElectricCurrent` |
| `ElectricCharge / Volume` | `ElectricChargeDensity` |
| `ElectricDipoleMoment / ElectricCharge` | `Length` |
| `Energy / ElectricCharge` | `ElectricPotentialDifference` |
| `Force / ElectricCharge` | `ElectricFieldStrength` |

### Defined units

**Unit type:** `ElectricChargeUnit`

**Base unit:** `BaseUnit` (`C`; coulomb)

**SI base unit:** `SIBaseUnit` (`A·s`; ampere second)

Composite factories: `CreateFrom(ElectricCurrentUnit, TimeUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Coulomb` | `C` | coulomb | yes |  |
| `ElementaryCharge` | `e` | elementary charge | yes |  |
| `Franklin` | `Fr` | franklin | yes |  |
| `Statcoulomb` | `statC` | statcoulomb | yes |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
