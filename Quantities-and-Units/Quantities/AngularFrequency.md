# AngularFrequency

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Angular frequency is the change of an angle per unit of time.

**SI unit:** `rad.s^-1`

### Practical use

Use `AngularFrequency` for oscillations, rotations, and conversion to ordinary frequency.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `AngularFrequency * Time` | `Angle` |
| `Time * AngularFrequency` | `Angle` |
| `Angle / AngularFrequency` | `Time` |

### Defined units

**Unit type:** `AngularFrequencyUnit`

**Base unit:** `BaseUnit` (`rad·s⁻¹`; radian per second)

**SI base unit:** `SIBaseUnit` (`rad·s⁻¹`; radian per second)

Composite factories: `CreateFrom(AngleUnit, TimeUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `RevolutionsPerMinute` | `rpm` | revolutions per minute | no |  |

### Non-standard behavior and API

`ToFrequency()` converts angular frequency to ordinary `Frequency`. It can throw `InvalidOperationException` when the current unit cannot be converted.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
