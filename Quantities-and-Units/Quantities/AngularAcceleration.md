# AngularAcceleration

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

The time rate of change of angular velocity

**SI unit:** `rad.s^-2`

### Practical use

Use `AngularAcceleration` for changes in angular velocity and rotational dynamics.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `AngularAcceleration * MomentOfInertia` | `Torque` |
| `AngularAcceleration * Time` | `AngularVelocity` |
| `MomentOfInertia * AngularAcceleration` | `Torque` |
| `Time * AngularAcceleration` | `AngularVelocity` |

### Defined units

**Unit type:** `AngularAccelerationUnit`

**Base unit:** `BaseUnit` (`rad·s⁻²`; radian per second squared)

**SI base unit:** `SIBaseUnit` (`rad·s⁻²`; radian per second squared)

Composite factories: `CreateFrom(AngleUnit, TimeUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
