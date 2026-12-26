# Absnap

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Absnap is the fifth time-integral of displacement

**SI unit:** `m.s^5`

### Practical use

Use `Absnap` for fifth time-integral of displacement calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Absnap * Time` | `Absackle` |
| `Absackle / Absnap` | `Time` |
| `Absnap / Abserk` | `Time` |
| `Absnap / Time` | `Abserk` |

### Defined units

**Unit type:** `AbsnapUnit`

**Base unit:** `BaseUnit` (`m·s⁵`; meter second to the fifth power)

**SI base unit:** `SIBaseUnit` (`m·s⁵`; meter second to the fifth power)

Composite factories: `CreateFrom(LengthUnit, TimeUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
