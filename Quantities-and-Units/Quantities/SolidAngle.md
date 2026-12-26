# SolidAngle

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

In geometry, a solid angle is a measure of the amount of the field of view from some particular point that a given object covers. That is, it is a measure of how large the object appears to an observer looking from that point.

**SI unit:** `sr`

### Practical use

Use `SolidAngle` for three-dimensional angles and radiometric geometry.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `LuminousIntensity * SolidAngle` | `LuminousFlux` |
| `RadiantIntensity * SolidAngle` | `Power` |
| `SolidAngle * LuminousIntensity` | `LuminousFlux` |
| `SolidAngle * RadiantIntensity` | `Power` |
| `LuminousFlux / SolidAngle` | `LuminousIntensity` |
| `Power / SolidAngle` | `RadiantIntensity` |

### Defined units

**Unit type:** `SolidAngleUnit`

**Base unit:** `BaseUnit` (`sr`; steradian)

**SI base unit:** `SIBaseUnit` (`rad²`; radian squared)

Composite factories: `CreateFrom(AngleUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Spat` | `sp` | spat | yes |  |
| `Steradian` | `sr` | steradian | yes |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
