# Angle

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

The ratio of circular arc length to radius

**SI unit:** `rad`

### Practical use

Use `Angle` for rotations, circular motion, and angular measurements.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Angle * Torque` | `Energy` |
| `Torque * Angle` | `Energy` |
| `Angle / AngularFrequency` | `Time` |
| `Angle / AngularVelocity` | `Time` |
| `Angle / Curvature` | `Length` |
| `Angle / Time` | `AngularFrequency` |

### Defined units

**Unit type:** `AngleUnit`

**Base unit:** `BaseUnit` (`rad`; radian)

**SI base unit:** `SIBaseUnit` (`rad`; radian)

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Arcminute` | `′` | arcminute | no |  |
| `Arcsecond` | `″` | arcsecond | no |  |
| `BinaryDegree` | `BAM` | binary degree | no |  |
| `Degree` | `deg` | degree | yes | alias |
| `Degree` | `°` | degree | yes |  |
| `Grad` | `gon` | gradian | yes | alias |
| `Grad` | `grad` | gradian | yes |  |
| `Grad` | `grade` | gradian | yes | alias |
| `Grad` | `ᵍ` | gradian | yes | alias |
| `HourAngle` | `h` | hour angle | no |  |
| `Point` | `point` | point | no |  |
| `Quadrant` | `quad` | quadrant | no |  |
| `Radian` | `rad` | radian | yes |  |
| `Revolution` | `r` | revolution | no |  |
| `Revolution` | `rev` | revolution | no | alias |
| `Turn` | `turn` | turn | no |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
