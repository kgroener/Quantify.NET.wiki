# Radiance

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Radiance is the radiant flux emitted per unit solid angle per unit projected area.

**SI unit:** `W.sr^-1.m^-2`

### Practical use

Use `Radiance` for radiant output per unit solid angle and projected area.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Area * Radiance` | `RadiantIntensity` |
| `Radiance * Area` | `RadiantIntensity` |

### Defined units

**Unit type:** `RadianceUnit`

**Base unit:** `BaseUnit` (`W·sr⁻¹·m⁻²`; watt per steradian meter squared)

**SI base unit:** `SIBaseUnit` (`W·sr⁻¹·m⁻²`; watt per steradian meter squared)

Composite factories: `CreateFrom(PowerUnit, SolidAngleUnit, LengthUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
