# AreaDensity

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Area density is the mass per unit area.

**SI unit:** `kg.m^-2`

### Practical use

Use `AreaDensity` for mass or other quantities distributed over an area.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Area * AreaDensity` | `Mass` |
| `AreaDensity * Area` | `Mass` |
| `AreaDensity / Density` | `Length` |
| `AreaDensity / Length` | `Density` |

### Defined units

**Unit type:** `AreaDensityUnit`

**Base unit:** `BaseUnit` (`kg·m⁻²`; kilogram per meter squared)

**SI base unit:** `SIBaseUnit` (`kg·m⁻²`; kilogram per meter squared)

Composite factories: `CreateFrom(MassUnit, LengthUnit)`, `CreateFrom(MassUnit, AreaUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
