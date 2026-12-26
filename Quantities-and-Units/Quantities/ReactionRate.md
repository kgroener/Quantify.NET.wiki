# ReactionRate

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Reaction rate is the amount of substance converted per unit volume per unit time.

**SI unit:** `mol.m^-3.s^-1`

### Practical use

Use `ReactionRate` for chemical reaction rates per unit volume and time.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `ReactionRate * Time` | `MolarConcentration` |
| `Time * ReactionRate` | `MolarConcentration` |

### Defined units

**Unit type:** `ReactionRateUnit`

**Base unit:** `BaseUnit` (`mol·m⁻³·s⁻¹`; mole per meter cubed second)

**SI base unit:** `SIBaseUnit` (`mol·m⁻³·s⁻¹`; mole per meter cubed second)

Composite factories: `CreateFrom(AmountOfSubstanceUnit, LengthUnit, TimeUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
