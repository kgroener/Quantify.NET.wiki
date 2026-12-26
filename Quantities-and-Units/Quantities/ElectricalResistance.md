# ElectricalResistance

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

The electrical resistance of an object is a measure of its opposition to the flow of electric current.

**SI unit:** `Ω`

### Practical use

Use `ElectricalResistance` for resistors and opposition to electric current.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Capacitance * ElectricalResistance` | `Time` |
| `ElectricCurrent * ElectricalResistance` | `ElectricPotentialDifference` |
| `ElectricalResistance * Capacitance` | `Time` |
| `ElectricalResistance * ElectricCurrent` | `ElectricPotentialDifference` |
| `ElectricalResistance * Length` | `ElectricalResistivity` |
| `Length * ElectricalResistance` | `ElectricalResistivity` |
| `ElectricPotential / ElectricalResistance` | `ElectricCurrent` |
| `ElectricPotentialDifference / ElectricalResistance` | `ElectricCurrent` |
| `ElectricalResistivity / ElectricalResistance` | `Length` |

### Defined units

**Unit type:** `ElectricalResistanceUnit`

**Base unit:** `BaseUnit` (`Ω`; ohm)

**SI base unit:** `SIBaseUnit` (`kg·m²·s⁻³·A⁻²`; kilogram meter squared per second cubed ampere squared)

Composite factories: `CreateFrom(MassUnit, LengthUnit, TimeUnit, ElectricCurrentUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Ohm` | `Ω` | ohm | yes |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
