# AmountOfSubstance

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Represents the quantity of amount of substance, the number of particles in a sample.

**SI unit:** `mol`

### Practical use

Use `AmountOfSubstance` for chemical amounts, molar calculations, and reaction stoichiometry.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `AmountOfSubstance * ChemicalPotential` | `Energy` |
| `AmountOfSubstance * MolarEnergy` | `Energy` |
| `ChemicalPotential * AmountOfSubstance` | `Energy` |
| `MolarEnergy * AmountOfSubstance` | `Energy` |
| `AmountOfSubstance / MolarConcentration` | `Volume` |
| `AmountOfSubstance / Volume` | `MolarConcentration` |
| `Energy / AmountOfSubstance` | `MolarEnergy` |

### Defined units

**Unit type:** `AmountOfSubstanceUnit`

**Base unit:** `BaseUnit` (`mol`; mole)

**SI base unit:** `SIBaseUnit` (`mol`; mole)

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Mole` | `mol` | mole | yes |  |
| `PoundMole` | `lb-mol` | pound-mole | no |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
