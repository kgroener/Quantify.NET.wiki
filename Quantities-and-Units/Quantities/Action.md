# Action

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Action is a quantity that describes how the balance of kinetic versus potential energy of a physical system changes with trajectory.

**SI unit:** `J/Hz`

### Practical use

Use `Action` for action-angle and Hamiltonian mechanics calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Action * Frequency` | `Energy` |
| `Frequency * Action` | `Energy` |
| `Action / Energy` | `Time` |
| `Action / Time` | `Energy` |
| `Energy / Action` | `Frequency` |

### Defined units

**Unit type:** `ActionUnit`

**Base unit:** `BaseUnit` (`J·Hz⁻¹`; joule per hertz)

**SI base unit:** `SIBaseUnit` (`kg·m²·s⁻¹`; kilogram meter squared per second)

Composite factories: `CreateFrom(EnergyUnit, FrequencyUnit)`, `CreateFrom(EnergyUnit, TimeUnit)`, `CreateFrom(MassUnit, LengthUnit, TimeUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
