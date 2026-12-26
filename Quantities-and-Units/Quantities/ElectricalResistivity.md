# ElectricalResistivity

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

The electrical resistivity of an object is a measure of its opposition to the flow of electric current per unit of length.

**SI unit:** `Ω.m`

### Practical use

Use `ElectricalResistivity` for material resistance to current flow.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `ElectricalResistivity / ElectricalResistance` | `Length` |
| `ElectricalResistivity / Length` | `ElectricalResistance` |

### Defined units

**Unit type:** `ElectricalResistivityUnit`

**Base unit:** `BaseUnit` (`Ω·m`; ohm meter)

**SI base unit:** `SIBaseUnit` (`kg·m³·s⁻³·A⁻²`; kilogram meter cubed per second cubed ampere squared)

Composite factories: `CreateFrom(MassUnit, LengthUnit, TimeUnit, ElectricCurrentUnit)`, `CreateFrom(ElectricalResistanceUnit, LengthUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
