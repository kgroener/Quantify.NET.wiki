# Weight

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Weight is the force exerted on an object due to gravity. Not to be confused with mass, which is the amount of matter in an object.

**SI unit:** `N`

### Practical use

Use `Weight` for gravitational force and weighing applications.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Weight / Acceleration` | `Mass` |
| `Weight / Mass` | `Acceleration` |

### Defined units

**Unit type:** `WeightUnit`

**Base unit:** `BaseUnit` (`N`; newton)

**SI base unit:** `SIBaseUnit` (`kg·m·s⁻²`; kilogram meter per second squared)

Composite factories: `CreateFrom(MassUnit, LengthUnit, TimeUnit)`, `CreateFrom(MassUnit, AccelerationUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Dyne` | `dyn` | dyne | yes |  |
| `GramWeight` | `gf` | gram-force | yes |  |
| `Kip` | `kip` | kip | no |  |
| `Newton` | `N` | newton | yes |  |
| `Pond` | `p` | pond | yes |  |
| `PoundWeight` | `lbf` | pound-force | no |  |
| `Poundal` | `pdl` | poundal | no |  |
| `Sthène` | `sn` | sthène | yes |  |
| `TonWeight` | `tf` | ton-force | yes |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
