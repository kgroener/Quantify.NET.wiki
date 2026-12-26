# MagneticFieldStrength

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

The strenght of a magnetic field

**SI unit:** `A.m^-1`

### Practical use

Use `MagneticFieldStrength` for magnetic field intensity and magnetic circuits.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Length * MagneticFieldStrength` | `ElectricCurrent` |
| `MagneticFieldStrength * Length` | `ElectricCurrent` |
| `MagneticFieldStrength * Permeability` | `MagneticFluxDensity` |
| `Permeability * MagneticFieldStrength` | `MagneticFluxDensity` |

### Defined units

**Unit type:** `MagneticFieldStrengthUnit`

**Base unit:** `BaseUnit` (`A·m⁻¹`; ampere per meter)

**SI base unit:** `SIBaseUnit` (`A·m⁻¹`; ampere per meter)

Composite factories: `CreateFrom(ElectricCurrentUnit, LengthUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
