# MagneticFlux

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Magnetic flux is the measure of the quantity of magnetism, taking into account the strength and the extent of a magnetic field.

**SI unit:** `Wb`

### Practical use

Use `MagneticFlux` for magnetic field through a surface and inductors.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `MagneticFlux * MagneticReluctance` | `ElectricCurrent` |
| `MagneticReluctance * MagneticFlux` | `ElectricCurrent` |
| `ElectricCurrent / MagneticFlux` | `MagneticReluctance` |
| `MagneticFlux / Area` | `MagneticFluxDensity` |
| `MagneticFlux / ElectricCurrent` | `Inductance` |
| `MagneticFlux / Inductance` | `ElectricCurrent` |
| `MagneticFlux / MagneticFluxDensity` | `Area` |
| `MagneticFlux / Time` | `ElectricPotentialDifference` |

### Defined units

**Unit type:** `MagneticFluxUnit`

**Base unit:** `BaseUnit` (`Wb`; weber)

**SI base unit:** `SIBaseUnit` (`kg·m²·s⁻²·A⁻¹`; kilogram meter squared per second squared ampere)

Composite factories: `CreateFrom(ElectricPotentialUnit, TimeUnit)`, `CreateFrom(MassUnit, LengthUnit, TimeUnit, ElectricCurrentUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Maxwell` | `Mx` | maxwell | no |  |
| `Weber` | `Wb` | weber | yes |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
