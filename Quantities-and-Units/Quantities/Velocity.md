# Velocity

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Velocity is the rate of change of the position of an object with respect to a frame of reference.

**SI unit:** `m.s^-1`

### Practical use

Use `Velocity` for speed and direction-aware motion calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Force * Velocity` | `Power` |
| `Mass * Velocity` | `Momentum` |
| `MassFlow * Velocity` | `Force` |
| `Time * Velocity` | `Length` |
| `Velocity * Force` | `Power` |
| `Velocity * Mass` | `Momentum` |
| `Velocity * MassFlow` | `Force` |
| `Velocity * Time` | `Length` |
| `Impulse / Velocity` | `Mass` |
| `Length / Velocity` | `Time` |
| `Momentum / Velocity` | `Mass` |
| `Power / Velocity` | `Force` |
| `Velocity / Acceleration` | `Time` |
| `Velocity / Time` | `Acceleration` |

### Defined units

**Unit type:** `VelocityUnit`

**Base unit:** `BaseUnit` (`m·s⁻¹`; meter per second)

**SI base unit:** `SIBaseUnit` (`m·s⁻¹`; meter per second)

Composite factories: `CreateFrom(LengthUnit, TimeUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Knot` | `kn` | knot | no |  |
| `MilesPerHour` | `mph` | miles per hour | no |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
