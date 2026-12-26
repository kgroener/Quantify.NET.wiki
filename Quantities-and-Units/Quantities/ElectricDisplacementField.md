# ElectricDisplacementField

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

The electric displacement field, also called electric flux density, is a vector field that appears in Maxwell's equations. It accounts for the electromagnetic effects of polarization and that of an electric field, combining the two in an auxiliary field.

**SI unit:** `C.m^-2`

### Practical use

Use `ElectricDisplacementField` for electromagnetic field and polarization calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Area * ElectricDisplacementField` | `ElectricCharge` |
| `ElectricDisplacementField * Area` | `ElectricCharge` |
| `ElectricCharge / ElectricDisplacementField` | `Area` |
| `ElectricDisplacementField / Permittivity` | `ElectricFieldStrength` |

### Defined units

**Unit type:** `ElectricDisplacementFieldUnit`

**Base unit:** `BaseUnit` (`C·m⁻²`; coulomb per meter squared)

**SI base unit:** `SIBaseUnit` (`A·s·m⁻²`; ampere second per meter squared)

Composite factories: `CreateFrom(ElectricChargeUnit, LengthUnit)`, `CreateFrom(ElectricChargeUnit, AreaUnit)`, `CreateFrom(ElectricCurrentUnit, TimeUnit, LengthUnit)`, `CreateFrom(ElectricCurrentUnit, TimeUnit, AreaUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
