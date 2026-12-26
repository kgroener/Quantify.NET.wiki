# ElectricalConductivity

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

The electrical conductance of an object is a measure of its ability to conduct an electric current per unit of length.

**SI unit:** `S.m^-1`

### Practical use

Use `ElectricalConductivity` for material conductivity and electrical transport.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `ElectricalConductivity * Length` | `ElectricalConductance` |
| `Length * ElectricalConductivity` | `ElectricalConductance` |
| `ElectricalConductance / ElectricalConductivity` | `Length` |

### Defined units

**Unit type:** `ElectricalConductivityUnit`

**Base unit:** `BaseUnit` (`S·m⁻¹`; siemens per meter)

**SI base unit:** `SIBaseUnit` (`s³·A²·kg⁻¹·m⁻³`; second cubed ampere squared per kilogram meter cubed)

Composite factories: `CreateFrom(MassUnit, LengthUnit, TimeUnit, ElectricCurrentUnit)`, `CreateFrom(TimeUnit, ElectricCurrentUnit, MassUnit, LengthUnit)`, `CreateFrom(ElectricalConductanceUnit, LengthUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
