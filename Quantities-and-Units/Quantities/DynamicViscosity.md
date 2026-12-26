# DynamicViscosity

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Dynamic viscosity is a measure of a fluid's resistance to deformation.

**SI unit:** `Pa.s`

### Practical use

Use `DynamicViscosity` for fluid resistance to shear and flow calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `DynamicViscosity / Density` | `KinematicViscosity` |
| `DynamicViscosity / KinematicViscosity` | `Density` |
| `DynamicViscosity / Pressure` | `Time` |
| `DynamicViscosity / Time` | `Pressure` |

### Defined units

**Unit type:** `DynamicViscosityUnit`

**Base unit:** `BaseUnit` (`Pa·s`; pascal second)

**SI base unit:** `SIBaseUnit` (`kg·m⁻¹·s⁻¹`; kilogram per meter second)

Composite factories: `CreateFrom(PressureUnit, TimeUnit)`, `CreateFrom(MassUnit, LengthUnit, TimeUnit)`, `CreateFrom(ForceUnit, TimeUnit, AreaUnit)`, `CreateFrom(ForceUnit, TimeUnit, LengthUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Poise` | `P` | poise | yes |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
