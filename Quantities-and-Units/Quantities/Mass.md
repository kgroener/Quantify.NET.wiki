# Mass

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Mass is a measure of the amount of matter in an object.

**SI unit:** `kg`

### Practical use

Use `Mass` for amount of matter, weighing, and mass-based calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `AbsorbedDose * Mass` | `Energy` |
| `Acceleration * Mass` | `Force` |
| `EquivalentDose * Mass` | `Energy` |
| `Mass * Acceleration` | `Force` |
| `Mass * EquivalentDose` | `Energy` |
| `Mass * SpecificHeatCapacity` | `HeatCapacity` |
| `Mass * Velocity` | `Momentum` |
| `MassConcentration * Mass` | `Mass` |
| `SpecificHeatCapacity * Mass` | `HeatCapacity` |
| `Velocity * Mass` | `Momentum` |
| `Energy / Mass` | `AbsorbedDose` |
| `Entropy / Mass` | `SpecificHeatCapacity` |
| `Force / Mass` | `Acceleration` |
| `HeatCapacity / Mass` | `SpecificHeatCapacity` |
| `Impulse / Mass` | `Velocity` |
| `Mass / Area` | `AreaDensity` |
| `Mass / Density` | `Volume` |
| `Mass / Length` | `LinearDensity` |
| `Mass / LinearDensity` | `Length` |
| `Mass / MassFlow` | `Time` |
| `Mass / Time` | `MassFlow` |
| `Mass / Volume` | `Density` |
| `Momentum / Mass` | `Velocity` |
| `Weight / Mass` | `Acceleration` |

### Defined units

**Unit type:** `MassUnit`

**Base unit:** `BaseUnit` (`kg`; kilogram)

**SI base unit:** `SIBaseUnit` (`kg`; kilogram)

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Gram` | `g` | gram | yes |  |
| `Ounce` | `oz` | ounce | no |  |
| `Pound` | `lb` | pound | no |  |
| `Ton` | `t` | ton | yes |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
