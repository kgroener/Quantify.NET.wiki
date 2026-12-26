# Area

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Area is the quantity that expresses the extent of a two-dimensional surface or shape in the plane.

**SI unit:** `m^2`

### Practical use

Use `Area` for surface area, land measurement, and area-based calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Area * AreaDensity` | `Mass` |
| `Area * ElectricCurrent` | `MagneticMoment` |
| `Area * ElectricCurrentDensity` | `ElectricCurrent` |
| `Area * ElectricDisplacementField` | `ElectricCharge` |
| `Area * HeatFlux` | `Power` |
| `Area * Illuminance` | `LuminousFlux` |
| `Area * Intensity` | `Power` |
| `Area * Irradiance` | `Power` |
| `Area * Length` | `Volume` |
| `Area * MagneticFluxDensity` | `MagneticFlux` |
| `Area * Pressure` | `Force` |
| `Area * Radiance` | `RadiantIntensity` |
| `AreaDensity * Area` | `Mass` |
| `ElectricCurrent * Area` | `MagneticMoment` |
| `ElectricCurrentDensity * Area` | `ElectricCurrent` |
| `ElectricDisplacementField * Area` | `ElectricCharge` |
| `HeatFlux * Area` | `Power` |
| `Illuminance * Area` | `LuminousFlux` |
| `Intensity * Area` | `Power` |
| `Irradiance * Area` | `Power` |
| `Length * Area` | `Volume` |
| `MagneticFluxDensity * Area` | `MagneticFlux` |
| `Pressure * Area` | `Force` |
| `Radiance * Area` | `RadiantIntensity` |
| `Area / Length` | `Length` |
| `ElectricCharge / Area` | `ElectricDisplacementField` |
| `ElectricCurrent / Area` | `ElectricCurrentDensity` |
| `Force / Area` | `Pressure` |
| `LuminousFlux / Area` | `Illuminance` |
| `MagneticFlux / Area` | `MagneticFluxDensity` |
| `MagneticMoment / Area` | `ElectricCurrent` |
| `Mass / Area` | `AreaDensity` |
| `Pressure / Area` | `Force` |
| `RadiantIntensity / Area` | `Radiance` |
| `Volume / Area` | `Length` |
| `VolumeFlow / Area` | `Velocity` |

### Defined units

**Unit type:** `AreaUnit`

**Base unit:** `BaseUnit` (`m²`; meter squared)

**SI base unit:** `SIBaseUnit` (`m²`; meter squared)

Composite factories: `CreateFrom(LengthUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Acre` | `ac` | acre | no |  |
| `Are` | `a` | are | yes |  |
| `Barn` | `b` | barn | yes |  |
| `Decare` | `daa` | decare | no |  |
| `Hectare` | `ha` | hectare | no |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
