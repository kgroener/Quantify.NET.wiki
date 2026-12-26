# InformationRate

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Information rate (bit rate) is the amount of information transferred or processed per unit of time.

**SI unit:** `b.s^-1`

### Practical use

Use `InformationRate` for bit rates, data transfer, and communications calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `InformationRate * Time` | `Information` |
| `Time * InformationRate` | `Information` |
| `Information / InformationRate` | `Time` |

### Defined units

**Unit type:** `InformationRateUnit`

**Base unit:** `BaseUnit` (`b·s⁻¹`; bit per second)

**SI base unit:** `SIBaseUnit` (`b·s⁻¹`; bit per second)

Composite factories: `CreateFrom(InformationUnit, TimeUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
