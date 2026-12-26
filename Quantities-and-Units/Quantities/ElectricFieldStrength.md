# ElectricFieldStrength

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

The electric field strength is a measure of the electric force per unit charge.

**SI unit:** `V.m^-1`

### Practical use

Use `ElectricFieldStrength` for electric fields and force per unit charge.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `ElectricCharge * ElectricFieldStrength` | `Force` |
| `ElectricFieldStrength * ElectricCharge` | `Force` |
| `ElectricFieldStrength * Length` | `ElectricPotentialDifference` |
| `ElectricFieldStrength * Permittivity` | `ElectricDisplacementField` |
| `Length * ElectricFieldStrength` | `ElectricPotentialDifference` |
| `Permittivity * ElectricFieldStrength` | `ElectricDisplacementField` |
| `ElectricPotentialDifference / ElectricFieldStrength` | `Length` |
| `Force / ElectricFieldStrength` | `ElectricCharge` |

### Defined units

**Unit type:** `ElectricFieldStrengthUnit`

**Base unit:** `BaseUnit` (`V·m⁻¹`; volt per meter)

**SI base unit:** `SIBaseUnit` (`kg·m·s⁻³·A⁻¹`; kilogram meter per second cubed ampere)

Composite factories: `CreateFrom(ElectricPotentialDifferenceUnit, LengthUnit)`, `CreateFrom(MassUnit, LengthUnit, TimeUnit, ElectricCurrentUnit)`, `CreateFrom(ForceUnit, ElectricChargeUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
