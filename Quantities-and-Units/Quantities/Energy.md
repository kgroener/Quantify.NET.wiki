# Energy

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Energy is the capacity to do work, where work is the action of a force through a distance.

**SI unit:** `J`

### Practical use

Use `Energy` for work, heat, power, and general energy calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Energy * Time` | `Action` |
| `Time * Energy` | `Action` |
| `Action / Energy` | `Time` |
| `Energy / AbsorbedDose` | `Mass` |
| `Energy / Action` | `Frequency` |
| `Energy / AmountOfSubstance` | `MolarEnergy` |
| `Energy / ChemicalPotential` | `AmountOfSubstance` |
| `Energy / ElectricCharge` | `ElectricPotentialDifference` |
| `Energy / EnergyDensity` | `Volume` |
| `Energy / Entropy` | `Temperature` |
| `Energy / Force` | `Length` |
| `Energy / Frequency` | `Action` |
| `Energy / Length` | `Force` |
| `Energy / Mass` | `AbsorbedDose` |
| `Energy / MolarEnergy` | `AmountOfSubstance` |
| `Energy / Power` | `Time` |
| `Energy / Temperature` | `Entropy` |
| `Energy / Time` | `Power` |
| `Energy / Volume` | `EnergyDensity` |

### Defined units

**Unit type:** `EnergyUnit`

**Base unit:** `BaseUnit` (`J`; joule)

**SI base unit:** `SIBaseUnit` (`kg·m²·s⁻²`; kilogram meter squared per second squared)

Composite factories: `CreateFrom(MassUnit, LengthUnit, TimeUnit)`, `CreateFrom(ForceUnit, LengthUnit)`, `CreateFrom(PowerUnit, TimeUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Btu` | `BTU` | British thermal unit | yes | alias |
| `Btu` | `Btu` | British thermal unit | yes |  |
| `Calorie` | `cal` | calorie | yes |  |
| `ElectronVolt` | `eV` | electronvolt | yes |  |
| `Erg` | `erg` | erg | no |  |
| `Foe` | `B` | bethe | no | alias |
| `Foe` | `foe` | foe | no |  |
| `FootPound` | `ft·lbf` | foot-pound | no |  |
| `Joule` | `J` | joule | yes |  |
| `WattHour` | `Wh` | watt-hour | yes |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
