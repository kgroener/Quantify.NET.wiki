# Frequency

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Frequency is the number of occurrences of a repeating event per unit of time.

**SI unit:** `Hz`

### Practical use

Use `Frequency` for cycles, waves, oscillations, and event rates.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Action * Frequency` | `Energy` |
| `Frequency * Action` | `Energy` |
| `Frequency * Length` | `Velocity` |
| `Length * Frequency` | `Velocity` |
| `Energy / Frequency` | `Action` |

### Defined units

**Unit type:** `FrequencyUnit`

**Base unit:** `BaseUnit` (`Hz`; hertz)

**SI base unit:** `SIBaseUnit` (`s⁻¹`; per second)

Composite factories: `CreateFrom(TimeUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `CyclePerSecond` | `cps` | cycle per second | no |  |
| `Hertz` | `Hz` | hertz | yes |  |
| `RevolutionsPerMinute` | `rpm` | revolutions per minute | no |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
