# Acceleration

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Acceleration is the rate of change of the velocity of an object with respect to time.

**SI unit:** `m.s^-2`

### Practical use

Use `Acceleration` for changes in velocity, motion, and mechanical simulations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Acceleration * Mass` | `Force` |
| `Acceleration * Time` | `Velocity` |
| `Mass * Acceleration` | `Force` |
| `Time * Acceleration` | `Velocity` |
| `Acceleration / Jerk` | `Time` |
| `Acceleration / Time` | `Jerk` |
| `Force / Acceleration` | `Mass` |
| `Velocity / Acceleration` | `Time` |
| `Weight / Acceleration` | `Mass` |

### Defined units

**Unit type:** `AccelerationUnit`

**Base unit:** `BaseUnit` (`m·s⁻²`; meter per second squared)

**SI base unit:** `SIBaseUnit` (`m·s⁻²`; meter per second squared)

Composite factories: `CreateFrom(LengthUnit, TimeUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
