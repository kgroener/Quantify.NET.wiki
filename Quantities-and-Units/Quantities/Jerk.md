# Jerk

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

The rate of change of acceleration over time.

**SI unit:** `m.s^-3`

### Practical use

Use `Jerk` for changes in acceleration and advanced motion calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Jerk * Time` | `Acceleration` |
| `Time * Jerk` | `Acceleration` |
| `Acceleration / Jerk` | `Time` |
| `Jerk / Time` | `Snap` |

### Defined units

**Unit type:** `JerkUnit`

**Base unit:** `BaseUnit` (`m·s⁻³`; meter per second cubed)

**SI base unit:** `SIBaseUnit` (`m·s⁻³`; meter per second cubed)

Composite factories: `CreateFrom(LengthUnit, TimeUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
