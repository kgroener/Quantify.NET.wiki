# KinematicViscosity

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Kinematic viscosity is defined as the ratio of dynamic viscosity to density.

**SI unit:** `m²·s⁻¹`

### Practical use

Use `KinematicViscosity` for fluid flow and viscosity-to-density calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Density * KinematicViscosity` | `DynamicViscosity` |
| `KinematicViscosity * Density` | `DynamicViscosity` |
| `DynamicViscosity / KinematicViscosity` | `Density` |

### Defined units

**Unit type:** `KinematicViscosityUnit`

**Base unit:** `BaseUnit` (`m²·s⁻¹`; meter squared per second)

**SI base unit:** `SIBaseUnit` (`m²·s⁻¹`; meter squared per second)

Composite factories: `CreateFrom(LengthUnit, TimeUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Stoke` | `St` | stoke | yes |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
