# Density

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Density is a measure of the amount of mass in a given volume.

**SI unit:** `kg.m^-3`

### Practical use

Use `Density` for mass per unit volume, mixtures, and buoyancy calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Density * KinematicViscosity` | `DynamicViscosity` |
| `Density * Length` | `AreaDensity` |
| `Density * Volume` | `Mass` |
| `Density * VolumeFlow` | `MassFlow` |
| `KinematicViscosity * Density` | `DynamicViscosity` |
| `Length * Density` | `AreaDensity` |
| `Volume * Density` | `Mass` |
| `VolumeFlow * Density` | `MassFlow` |
| `AreaDensity / Density` | `Length` |
| `DynamicViscosity / Density` | `KinematicViscosity` |
| `Mass / Density` | `Volume` |
| `MassFlow / Density` | `VolumeFlow` |

### Defined units

**Unit type:** `DensityUnit`

**Base unit:** `BaseUnit` (`kg·m⁻³`; kilogram per cubic meter)

**SI base unit:** `SIBaseUnit` (`kg·m⁻³`; kilogram per cubic meter)

Composite factories: `CreateFrom(MassUnit, VolumeUnit)`, `CreateFrom(MassUnit, LengthUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
