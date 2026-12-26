# EnergyDensity

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Energy density is the amount of energy stored in a given system or region of space per unit volume.

**SI unit:** `J.m^-3`

### Practical use

Use `EnergyDensity` for energy stored per unit volume.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `EnergyDensity * Volume` | `Energy` |
| `Volume * EnergyDensity` | `Energy` |
| `Energy / EnergyDensity` | `Volume` |

### Defined units

**Unit type:** `EnergyDensityUnit`

**Base unit:** `BaseUnit` (`J·m⁻³`; joule per meter cubed)

**SI base unit:** `SIBaseUnit` (`kg·m⁻¹·s⁻²`; kilogram per meter second squared)

Composite factories: `CreateFrom(EnergyUnit, LengthUnit)`, `CreateFrom(EnergyUnit, VolumeUnit)`, `CreateFrom(MassUnit, LengthUnit, TimeUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
