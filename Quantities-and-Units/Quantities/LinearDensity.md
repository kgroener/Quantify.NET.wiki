# LinearDensity

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

linear density is a measure of mass per unit of length

**SI unit:** `kg.m^-1`

### Practical use

Use `LinearDensity` for mass or other quantities distributed along a length.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Length * LinearDensity` | `Mass` |
| `LinearDensity * Length` | `Mass` |
| `Mass / LinearDensity` | `Length` |

### Defined units

**Unit type:** `LinearDensityUnit`

**Base unit:** `BaseUnit` (`kg·m⁻¹`; kilogram per meter)

**SI base unit:** `SIBaseUnit` (`kg·m⁻¹`; kilogram per meter)

Composite factories: `CreateFrom(MassUnit, LengthUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Denier` | `den` | denier | no |  |
| `Tex` | `tex` | tex | yes |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
