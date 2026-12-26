# Momentum

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Momentum is the product of the mass and velocity of an object.

**SI unit:** `kg.m.s^-1`

### Practical use

Use `Momentum` for linear motion and collision calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Momentum / Mass` | `Velocity` |
| `Momentum / Time` | `Force` |
| `Momentum / Velocity` | `Mass` |

### Defined units

**Unit type:** `MomentumUnit`

**Base unit:** `BaseUnit` (`kg·m·s⁻¹`; kilogram meter per second)

**SI base unit:** `SIBaseUnit` (`kg·m·s⁻¹`; kilogram meter per second)

Composite factories: `CreateFrom(MassUnit, VelocityUnit)`, `CreateFrom(MassUnit, LengthUnit, TimeUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
