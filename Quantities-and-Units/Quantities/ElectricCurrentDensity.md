# ElectricCurrentDensity

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Electric current density is the electric current per unit area.

**SI unit:** `A.m^-2`

### Practical use

Use `ElectricCurrentDensity` for current distributed per unit area.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Area * ElectricCurrentDensity` | `ElectricCurrent` |
| `ElectricCurrentDensity * Area` | `ElectricCurrent` |
| `ElectricCurrent / ElectricCurrentDensity` | `Area` |

### Defined units

**Unit type:** `ElectricCurrentDensityUnit`

**Base unit:** `BaseUnit` (`A·m⁻²`; ampere per meter squared)

**SI base unit:** `SIBaseUnit` (`A·m⁻²`; ampere per meter squared)

Composite factories: `CreateFrom(ElectricCurrentUnit, AreaUnit)`, `CreateFrom(ElectricCurrentUnit, LengthUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
