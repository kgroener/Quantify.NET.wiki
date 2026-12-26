# MolarEnergy

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Molar energy is the amount of energy per amount of substance.

**SI unit:** `J.mol^-1`

### Practical use

Use `MolarEnergy` for energy per amount of substance in chemistry.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `AmountOfSubstance * MolarEnergy` | `Energy` |
| `MolarEnergy * AmountOfSubstance` | `Energy` |
| `Energy / MolarEnergy` | `AmountOfSubstance` |

### Defined units

**Unit type:** `MolarEnergyUnit`

**Base unit:** `BaseUnit` (`J·mol⁻¹`; joule per mole)

**SI base unit:** `SIBaseUnit` (`kg·m²·s⁻²·mol⁻¹`; kilogram meter squared per second squared mole)

Composite factories: `CreateFrom(EnergyUnit, AmountOfSubstanceUnit)`, `CreateFrom(MassUnit, LengthUnit, TimeUnit, AmountOfSubstanceUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
