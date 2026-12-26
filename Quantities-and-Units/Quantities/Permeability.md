# Permeability

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Permeability is a measure of how easily a material allows magnetic field lines to pass through it.

**SI unit:** `H.m^-1`

### Practical use

Use `Permeability` for magnetic material properties and magnetic circuit calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `MagneticFieldStrength * Permeability` | `MagneticFluxDensity` |
| `Permeability * MagneticFieldStrength` | `MagneticFluxDensity` |
| `MagneticFluxDensity / Permeability` | `MagneticFieldStrength` |

### Defined units

**Unit type:** `PermeabilityUnit`

**Base unit:** `BaseUnit` (`H·m⁻¹`; henry per meter)

**SI base unit:** `SIBaseUnit` (`kg·m·s⁻²·A⁻²`; kilogram meter per second squared ampere squared)

Composite factories: `CreateFrom(InductanceUnit, LengthUnit)`, `CreateFrom(MassUnit, LengthUnit, TimeUnit, ElectricCurrentUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
