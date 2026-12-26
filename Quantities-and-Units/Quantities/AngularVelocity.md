# AngularVelocity

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Angular velocity is the rate of change of angular displacement with respect to time.

**SI unit:** `rad.s^-1`

### Practical use

Use `AngularVelocity` for rotational speed and angular motion.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `AngularVelocity * MomentOfInertia` | `AngularMomentum` |
| `AngularVelocity * Time` | `Angle` |
| `AngularVelocity * Torque` | `Power` |
| `MomentOfInertia * AngularVelocity` | `AngularMomentum` |
| `Time * AngularVelocity` | `Angle` |
| `Torque * AngularVelocity` | `Power` |
| `Angle / AngularVelocity` | `Time` |
| `AngularMomentum / AngularVelocity` | `MomentOfInertia` |
| `AngularVelocity / Time` | `AngularAcceleration` |
| `Power / AngularVelocity` | `Torque` |

### Defined units

**Unit type:** `AngularVelocityUnit`

**Base unit:** `BaseUnit` (`rad·s⁻¹`; radian per second)

**SI base unit:** `SIBaseUnit` (`rad·s⁻¹`; radian per second)

Composite factories: `CreateFrom(AngleUnit, TimeUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
