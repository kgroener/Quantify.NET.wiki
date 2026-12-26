# Length

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Length is a measure of distance between two points.

**SI unit:** `m`

### Practical use

Use `Length` for distance, dimensions, and length-based engineering calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Area * Length` | `Volume` |
| `Curvature * Length` | `Angle` |
| `Density * Length` | `AreaDensity` |
| `ElectricCharge * Length` | `ElectricDipoleMoment` |
| `ElectricFieldStrength * Length` | `ElectricPotentialDifference` |
| `ElectricalConductivity * Length` | `ElectricalConductance` |
| `ElectricalResistance * Length` | `ElectricalResistivity` |
| `Force * Length` | `Energy` |
| `Frequency * Length` | `Velocity` |
| `Length * Area` | `Volume` |
| `Length * Curvature` | `Angle` |
| `Length * Density` | `AreaDensity` |
| `Length * ElectricCharge` | `ElectricDipoleMoment` |
| `Length * ElectricFieldStrength` | `ElectricPotentialDifference` |
| `Length * ElectricalConductivity` | `ElectricalConductance` |
| `Length * ElectricalResistance` | `ElectricalResistivity` |
| `Length * Force` | `Energy` |
| `Length * Frequency` | `Velocity` |
| `Length * Length` | `Area` |
| `Length * LinearDensity` | `Mass` |
| `Length * MagneticFieldStrength` | `ElectricCurrent` |
| `Length * PressureGradient` | `Pressure` |
| `Length * TemperatureGradient` | `TemperatureDifference` |
| `Length * ThermalResistivity` | `ThermalInsulance` |
| `LinearDensity * Length` | `Mass` |
| `MagneticFieldStrength * Length` | `ElectricCurrent` |
| `PressureGradient * Length` | `Pressure` |
| `TemperatureGradient * Length` | `TemperatureDifference` |
| `ThermalResistivity * Length` | `ThermalInsulance` |
| `Absement / Length` | `Time` |
| `Area / Length` | `Length` |
| `AreaDensity / Length` | `Density` |
| `ElectricCurrent / Length` | `MagneticFieldStrength` |
| `ElectricDipoleMoment / Length` | `ElectricCharge` |
| `ElectricPotentialDifference / Length` | `ElectricFieldStrength` |
| `ElectricalConductance / Length` | `ElectricalConductivity` |
| `ElectricalResistivity / Length` | `ElectricalResistance` |
| `Energy / Length` | `Force` |
| `Length / Time` | `Velocity` |
| `Length / Velocity` | `Time` |
| `Mass / Length` | `LinearDensity` |
| `Pressure / Length` | `PressureGradient` |
| `TemperatureDifference / Length` | `TemperatureGradient` |
| `ThermalInsulance / Length` | `ThermalResistivity` |
| `Torque / Length` | `Force` |
| `Volume / Length` | `Area` |
| `Work / Length` | `Force` |

### Defined units

**Unit type:** `LengthUnit`

**Base unit:** `BaseUnit` (`m`; meter)

**SI base unit:** `SIBaseUnit` (`m`; meter)

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Angstrom` | `Å` | ångström | no |  |
| `AstronomicalUnit` | `AU` | astronomical unit | no |  |
| `Chain` | `ch` | chain | no |  |
| `Fathom` | `fathom` | fathom | no |  |
| `Foot` | `'` | foot | no | alias |
| `Foot` | `ft` | foot | no |  |
| `Furlong` | `fur` | furlong | no |  |
| `Hand` | `h` | hand | no |  |
| `Inch` | `"` | inch | no | alias |
| `Inch` | `in` | inch | no |  |
| `League` | `league` | league | no |  |
| `LightYear` | `ly` | light-year | no |  |
| `Meter` | `m` | meter | yes |  |
| `Mile` | `mi` | mile | no |  |
| `NauticalMile` | `nmi` | nautical mile | no |  |
| `Parsec` | `pc` | parsec | yes |  |
| `Perch` | `perch` | perch | no |  |
| `Pole` | `pole` | pole | no |  |
| `Rod` | `rd` | rod | no |  |
| `Yard` | `yd` | yard | no |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
