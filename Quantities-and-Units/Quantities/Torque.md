# Torque

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Torque is a measure of the force that can cause an object to rotate about an axis.

**SI unit:** `N.m`

### Practical use

Use `Torque` for rotational force and mechanical torque calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Angle * Torque` | `Energy` |
| `AngularVelocity * Torque` | `Power` |
| `Torque * Angle` | `Energy` |
| `Torque * AngularVelocity` | `Power` |
| `Power / Torque` | `AngularVelocity` |
| `Torque / Force` | `Length` |
| `Torque / Length` | `Force` |

### Defined units

**Unit type:** `TorqueUnit`

**Base unit:** `BaseUnit` (`N·m`; newton meter)

**SI base unit:** `SIBaseUnit` (`kg·m²·s⁻²`; kilogram meter squared per second squared)

Composite factories: `CreateFrom(ForceUnit, LengthUnit)`, `CreateFrom(MassUnit, LengthUnit, TimeUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
