# MagneticFluxDensity

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Magnetic flux density is a measure of the strength of a magnetic field over a given area.

**SI unit:** `T`

### Practical use

Use `MagneticFluxDensity` for magnetic field strength per unit area.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Area * MagneticFluxDensity` | `MagneticFlux` |
| `MagneticFluxDensity * Area` | `MagneticFlux` |
| `MagneticFluxDensity * MagneticMoment` | `Torque` |
| `MagneticMoment * MagneticFluxDensity` | `Torque` |
| `MagneticFlux / MagneticFluxDensity` | `Area` |
| `MagneticFluxDensity / Permeability` | `MagneticFieldStrength` |

### Defined units

**Unit type:** `MagneticFluxDensityUnit`

**Base unit:** `BaseUnit` (`T`; tesla)

**SI base unit:** `SIBaseUnit` (`kg·s⁻²·A⁻¹`; kilogram per second squared ampere)

Composite factories: `CreateFrom(MagneticFluxUnit, AreaUnit)`, `CreateFrom(MagneticFluxUnit, LengthUnit)`, `CreateFrom(MassUnit, TimeUnit, ElectricCurrentUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Gauss` | `G` | gauss | no |  |
| `Tesla` | `T` | tesla | yes |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
