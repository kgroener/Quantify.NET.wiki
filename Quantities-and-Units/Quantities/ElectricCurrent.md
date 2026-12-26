# ElectricCurrent

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Electric current is the rate of flow of electric charge past a point or region.

**SI unit:** `A`

### Practical use

Use `ElectricCurrent` for current flow in circuits and conductors.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Area * ElectricCurrent` | `MagneticMoment` |
| `ElectricCurrent * Area` | `MagneticMoment` |
| `ElectricCurrent * ElectricPotentialDifference` | `Power` |
| `ElectricCurrent * ElectricalResistance` | `ElectricPotentialDifference` |
| `ElectricCurrent * Impedance` | `ElectricPotentialDifference` |
| `ElectricCurrent * Inductance` | `MagneticFlux` |
| `ElectricCurrent * Time` | `ElectricCharge` |
| `ElectricPotentialDifference * ElectricCurrent` | `Power` |
| `ElectricalResistance * ElectricCurrent` | `ElectricPotentialDifference` |
| `Impedance * ElectricCurrent` | `ElectricPotentialDifference` |
| `Inductance * ElectricCurrent` | `MagneticFlux` |
| `Time * ElectricCurrent` | `ElectricCharge` |
| `ElectricCharge / ElectricCurrent` | `Time` |
| `ElectricCurrent / Area` | `ElectricCurrentDensity` |
| `ElectricCurrent / ElectricCurrentDensity` | `Area` |
| `ElectricCurrent / ElectricPotentialDifference` | `ElectricalConductance` |
| `ElectricCurrent / ElectricalConductance` | `ElectricPotentialDifference` |
| `ElectricCurrent / Length` | `MagneticFieldStrength` |
| `ElectricCurrent / MagneticFlux` | `MagneticReluctance` |
| `ElectricCurrent / MagneticReluctance` | `MagneticFlux` |
| `ElectricPotentialDifference / ElectricCurrent` | `ElectricalResistance` |
| `MagneticFlux / ElectricCurrent` | `Inductance` |
| `MagneticMoment / ElectricCurrent` | `Area` |
| `Power / ElectricCurrent` | `ElectricPotentialDifference` |

### Defined units

**Unit type:** `ElectricCurrentUnit`

**Base unit:** `BaseUnit` (`A`; ampere)

**SI base unit:** `SIBaseUnit` (`A`; ampere)

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Ampere` | `A` | ampere | yes |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
