# ElectricPotentialDifference / Voltage

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## ElectricPotentialDifference

Electric potential difference is the difference in electric potential between two points

**SI unit:** `V`

### Practical use

Use `ElectricPotentialDifference` for voltage, batteries, circuits, and potential differences.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `ElectricCharge * ElectricPotentialDifference` | `Energy` |
| `ElectricCurrent * ElectricPotentialDifference` | `Power` |
| `ElectricPotentialDifference * ElectricCharge` | `Energy` |
| `ElectricPotentialDifference * ElectricCurrent` | `Power` |
| `ElectricPotentialDifference * ElectricalConductance` | `ElectricCurrent` |
| `ElectricalConductance * ElectricPotentialDifference` | `ElectricCurrent` |
| `ElectricPotential + ElectricPotentialDifference` | `ElectricPotential` |
| `ElectricPotential - ElectricPotentialDifference` | `ElectricPotential` |
| `ElectricCharge / ElectricPotentialDifference` | `Capacitance` |
| `ElectricCurrent / ElectricPotentialDifference` | `ElectricalConductance` |
| `ElectricPotentialDifference / ElectricCurrent` | `ElectricalResistance` |
| `ElectricPotentialDifference / ElectricFieldStrength` | `Length` |
| `ElectricPotentialDifference / ElectricalResistance` | `ElectricCurrent` |
| `ElectricPotentialDifference / Length` | `ElectricFieldStrength` |
| `Power / ElectricPotentialDifference` | `ElectricCurrent` |

### Defined units

**Unit type:** `ElectricPotentialDifferenceUnit`

**Base unit:** `BaseUnit` (`V`; volt)

**SI base unit:** `SIBaseUnit` (`kg·m²·s⁻³·A⁻¹`; kilogram meter squared per second cubed ampere)

Composite factories: `CreateFrom(EnergyUnit, ElectricChargeUnit)`, `CreateFrom(MassUnit, LengthUnit, TimeUnit, ElectricCurrentUnit)`, `CreateFrom(ElectricPotentialUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Statvolt` | `statV` | statvolt | yes |  |
| `Volt` | `V` | volt | yes |  |

### Non-standard behavior and API

This is the difference form of electric potential. It is implicitly convertible with `Voltage`; see the `Voltage` section on this page.

## Voltage

Voltage is commonly used to describe an electric potential difference between two points.

**SI unit:** `V`

### Practical use

Use `Voltage` for batteries, supplies, circuits, and potential differences.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

No additional cross-quantity operators are declared beyond the common generated operations.

### Defined units

**Unit type:** `VoltageUnit`

**Base unit:** `BaseUnit` (`V`; volt)

**SI base unit:** `SIBaseUnit` (`V`; volt)

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Statvolt` | `statV` | statvolt | yes |  |
| `Volt` | `V` | volt | yes |  |

### Non-standard behavior and API

`Voltage` is a separate quantity type with `VoltageUnit`, but it is implicitly convertible to and from `ElectricPotentialDifference`.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
