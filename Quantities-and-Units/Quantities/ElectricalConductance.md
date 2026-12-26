# ElectricalConductance

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

The electrical conductance of an object is a measure of its ability to conduct an electric current.

**SI unit:** `S`

### Practical use

Use `ElectricalConductance` for the ease with which a component conducts current.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `ElectricPotentialDifference * ElectricalConductance` | `ElectricCurrent` |
| `ElectricalConductance * ElectricPotentialDifference` | `ElectricCurrent` |
| `ElectricCurrent / ElectricalConductance` | `ElectricPotentialDifference` |
| `ElectricalConductance / ElectricalConductivity` | `Length` |
| `ElectricalConductance / Length` | `ElectricalConductivity` |

### Defined units

**Unit type:** `ElectricalConductanceUnit`

**Base unit:** `BaseUnit` (`S`; siemens)

**SI base unit:** `SIBaseUnit` (`s³·A²·kg⁻¹·m⁻²`; second cubed ampere squared per kilogram meter squared)

Composite factories: `CreateFrom(MassUnit, LengthUnit, TimeUnit, ElectricCurrentUnit)`, `CreateFrom(TimeUnit, ElectricCurrentUnit, MassUnit, LengthUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Mho` | `℧` | mho | yes |  |
| `Siemens` | `S` | siemens | yes |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
