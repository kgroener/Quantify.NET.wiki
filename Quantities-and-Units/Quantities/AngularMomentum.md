# AngularMomentum

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Angular momentum describes the rotary intertia of an object or system about an axis.

**SI unit:** `kg.m^2.s^-1`

### Practical use

Use `AngularMomentum` for rotational motion and conservation-of-momentum calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `AngularMomentum / AngularVelocity` | `MomentOfInertia` |
| `AngularMomentum / MomentOfInertia` | `AngularVelocity` |

### Defined units

**Unit type:** `AngularMomentumUnit`

**Base unit:** `BaseUnit` (`kg·m²·s⁻¹`; kilogram meter squared per second)

**SI base unit:** `SIBaseUnit` (`kg·m²·s⁻¹`; kilogram meter squared per second)

Composite factories: `CreateFrom(MassUnit, LengthUnit, TimeUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
