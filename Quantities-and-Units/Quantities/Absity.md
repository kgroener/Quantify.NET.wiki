# Absity

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Absity is the second time-integral of displacement

**SI unit:** `m.s^2`

### Practical use

Use `Absity` for second time-integral of displacement calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Absity * Time` | `Abseleration` |
| `Abseleration / Absity` | `Time` |
| `Absity / Absement` | `Time` |
| `Absity / Time` | `Absement` |

### Defined units

**Unit type:** `AbsityUnit`

**Base unit:** `BaseUnit` (`m·s²`; meter second squared)

**SI base unit:** `SIBaseUnit` (`m·s²`; meter second squared)

Composite factories: `CreateFrom(LengthUnit, TimeUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
