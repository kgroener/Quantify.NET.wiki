# ElectricChargeDensity

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

The electric charge density is a measure of the electric charge per unit volume.

**SI unit:** `C.m^-3`

### Practical use

Use `ElectricChargeDensity` for charge distributed per unit volume.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `ElectricChargeDensity * Volume` | `ElectricCharge` |
| `Volume * ElectricChargeDensity` | `ElectricCharge` |
| `ElectricCharge / ElectricChargeDensity` | `Volume` |

### Defined units

**Unit type:** `ElectricChargeDensityUnit`

**Base unit:** `BaseUnit` (`C·m⁻³`; coulomb per meter cubed)

**SI base unit:** `SIBaseUnit` (`s·A·m⁻³`; second ampere per meter cubed)

Composite factories: `CreateFrom(ElectricChargeUnit, LengthUnit)`, `CreateFrom(ElectricChargeUnit, VolumeUnit)`, `CreateFrom(TimeUnit, ElectricCurrentUnit, LengthUnit)`, `CreateFrom(TimeUnit, ElectricCurrentUnit, VolumeUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
