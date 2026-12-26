# MolarConcentration

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Molar concentration is the amount of substance per unit volume.

**SI unit:** `mol.m^-3`

### Practical use

Use `MolarConcentration` for molarity and chemical solution calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `MolarConcentration * Volume` | `AmountOfSubstance` |
| `Volume * MolarConcentration` | `AmountOfSubstance` |
| `AmountOfSubstance / MolarConcentration` | `Volume` |
| `MolarConcentration / Time` | `ReactionRate` |

### Defined units

**Unit type:** `MolarConcentrationUnit`

**Base unit:** `BaseUnit` (`mol·m⁻³`; mole per cubic meter)

**SI base unit:** `SIBaseUnit` (`mol·m⁻³`; mole per cubic meter)

Composite factories: `CreateFrom(AmountOfSubstanceUnit, VolumeUnit)`, `CreateFrom(AmountOfSubstanceUnit, LengthUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
