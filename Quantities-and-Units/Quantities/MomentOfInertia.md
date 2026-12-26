# MomentOfInertia

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Moment of inertia is a physical quantity that describes how much torque is required for a desired angular acceleration about a rotational axis. It depends on the mass distribution of the object relative to the axis of rotation.

**SI unit:** `kg.m^2`

### Practical use

Use `MomentOfInertia` for rotational dynamics and rigid-body mechanics.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `AngularAcceleration * MomentOfInertia` | `Torque` |
| `AngularVelocity * MomentOfInertia` | `AngularMomentum` |
| `MomentOfInertia * AngularAcceleration` | `Torque` |
| `MomentOfInertia * AngularVelocity` | `AngularMomentum` |
| `AngularMomentum / MomentOfInertia` | `AngularVelocity` |

### Defined units

**Unit type:** `MomentOfInertiaUnit`

**Base unit:** `BaseUnit` (`kg·m²`; kilogram meter squared)

**SI base unit:** `SIBaseUnit` (`kg·m²`; kilogram meter squared)

Composite factories: `CreateFrom(MassUnit, LengthUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
