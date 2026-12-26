# RadiantIntensity

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Radiant intensity is the radiant flux emitted per unit solid angle.

**SI unit:** `W.sr^-1`

### Practical use

Use `RadiantIntensity` for radiant output per unit solid angle.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `RadiantIntensity * SolidAngle` | `Power` |
| `SolidAngle * RadiantIntensity` | `Power` |
| `Power / RadiantIntensity` | `SolidAngle` |
| `RadiantIntensity / Area` | `Radiance` |

### Defined units

**Unit type:** `RadiantIntensityUnit`

**Base unit:** `BaseUnit` (`W·sr⁻¹`; watt per steradian)

**SI base unit:** `SIBaseUnit` (`W·sr⁻¹`; watt per steradian)

Composite factories: `CreateFrom(PowerUnit, SolidAngleUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
