# Impulse

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Impulse is the integral of force with respect to time, representing the change in momentum of an object.

**SI unit:** `N.s`

### Practical use

Use `Impulse` for force over time and momentum-change calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Impulse / Force` | `Time` |
| `Impulse / Mass` | `Velocity` |
| `Impulse / Time` | `Force` |
| `Impulse / Velocity` | `Mass` |

### Defined units

**Unit type:** `ImpulseUnit`

**Base unit:** `BaseUnit` (`N·s`; newton second)

**SI base unit:** `SIBaseUnit` (`kg·m·s⁻¹`; kilogram meter per second)

Composite factories: `CreateFrom(ForceUnit, TimeUnit)`, `CreateFrom(MassUnit, LengthUnit, TimeUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
