# Force

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Force is the push or pull exerted on an object to change its motion.

**SI unit:** `N`

### Practical use

Use `Force` for mechanical forces, structures, and dynamics.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Force * Length` | `Energy` |
| `Force * Time` | `Impulse` |
| `Force * Velocity` | `Power` |
| `Length * Force` | `Energy` |
| `Time * Force` | `Impulse` |
| `Velocity * Force` | `Power` |
| `Energy / Force` | `Length` |
| `Force / Acceleration` | `Mass` |
| `Force / Area` | `Pressure` |
| `Force / ElectricCharge` | `ElectricFieldStrength` |
| `Force / ElectricFieldStrength` | `ElectricCharge` |
| `Force / Mass` | `Acceleration` |
| `Force / Pressure` | `Area` |
| `Impulse / Force` | `Time` |
| `Power / Force` | `Velocity` |
| `Torque / Force` | `Length` |

### Defined units

**Unit type:** `ForceUnit`

**Base unit:** `BaseUnit` (`N`; newton)

**SI base unit:** `SIBaseUnit` (`kg·m·s⁻²`; kilogram meter per second squared)

Composite factories: `CreateFrom(MassUnit, LengthUnit, TimeUnit)`, `CreateFrom(MassUnit, AccelerationUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Dyne` | `dyn` | dyne | yes |  |
| `GramForce` | `gf` | gram-force | yes |  |
| `Kip` | `kip` | kip | no |  |
| `Newton` | `N` | newton | yes |  |
| `Pond` | `p` | pond | yes |  |
| `PoundForce` | `lbf` | pound-force | no |  |
| `Poundal` | `pdl` | poundal | no |  |
| `Sthène` | `sn` | sthène | yes |  |
| `TonForce` | `tf` | ton-force | yes |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
