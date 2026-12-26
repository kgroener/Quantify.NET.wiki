# Entropy

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Entropy is a scientific concept, most commonly associated with states of disorder, randomness, or uncertainty. It is a measure of the amount of energy in a physical system that is not available to do work.

**SI unit:** `J.K^-1`

### Practical use

Use `Entropy` for thermodynamics, heat transfer, and disorder calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Entropy * Temperature` | `Energy` |
| `Temperature * Entropy` | `Energy` |
| `Energy / Entropy` | `Temperature` |
| `Entropy / Mass` | `SpecificHeatCapacity` |

### Defined units

**Unit type:** `EntropyUnit`

**Base unit:** `BaseUnit` (`J·K⁻¹`; joule per Kelvin)

**SI base unit:** `SIBaseUnit` (`kg·m²·s⁻²·K⁻¹`; kilogram meter squared per second squared Kelvin)

Composite factories: `CreateFrom(EnergyUnit, TemperatureUnit)`, `CreateFrom(MassUnit, LengthUnit, TimeUnit, TemperatureUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
