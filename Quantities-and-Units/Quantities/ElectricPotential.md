# ElectricPotential

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Electric potential is defined as the amount of work/energy needed per unit of electric charge to move the charge from a reference point to a specific point in an electric field.

**SI unit:** `V`

### Practical use

Use `ElectricPotential` for absolute electric potential and reference-point calculations.

### Arithmetic

`ElectricPotential` supports scalar operations and division to `Ratio`. Use `ElectricPotentialDifference` for deltas; absolute potential is not scaled by a ratio. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Capacitance * ElectricPotential` | `ElectricCharge` |
| `ElectricCharge * ElectricPotential` | `Energy` |
| `ElectricPotential * Capacitance` | `ElectricCharge` |
| `ElectricPotential * ElectricCharge` | `Energy` |
| `ElectricPotential + ElectricPotentialDifference` | `ElectricPotential` |
| `ElectricPotential - ElectricPotentialDifference` | `ElectricPotential` |
| `ElectricPotential / ElectricalResistance` | `ElectricCurrent` |

### Defined units

**Unit type:** `ElectricPotentialUnit`

**Base unit:** `BaseUnit` (`V`; volt)

**SI base unit:** `SIBaseUnit` (`kg·m²·s⁻³·A⁻¹`; kilogram meter squared per second cubed ampere)

Composite factories: `CreateFrom(EnergyUnit, ElectricChargeUnit)`, `CreateFrom(MassUnit, LengthUnit, TimeUnit, ElectricCurrentUnit)`, `CreateFrom(PowerUnit, ElectricCurrentUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Volt` | `V` | volt | yes |  |

### Non-standard behavior and API

This is a reference-point quantity. Use `ElectricPotentialDifference` for potential differences; absolute potential is not interchangeable with a difference and is excluded from ratio scaling.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
