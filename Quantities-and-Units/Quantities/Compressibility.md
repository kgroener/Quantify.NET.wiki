# Compressibility

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Compressibility is a measure of the relative volume change of a fluid or solid as a response to a pressure (or mean stress) change.

**SI unit:** `Pa^-1`

### Practical use

Use `Compressibility` for fluid and solid volume changes under pressure.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Compressibility * Pressure` | `double` |
| `Pressure * Compressibility` | `double` |

### Defined units

**Unit type:** `CompressibilityUnit`

**Base unit:** `BaseUnit` (`Pa⁻¹`; per pascal)

**SI base unit:** `SIBaseUnit` (`m·s²·kg⁻¹`; meter second squared per kilogram)

Composite factories: `CreateFrom(PressureUnit)`, `CreateFrom(AreaUnit, ForceUnit)`, `CreateFrom(LengthUnit, ForceUnit)`, `CreateFrom(LengthUnit, TimeUnit, MassUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
