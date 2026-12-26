# Illuminance

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Illuminance is the total luminous flux incident on a surface, per unit area

**SI unit:** `lx`

### Practical use

Use `Illuminance` for light falling on a surface and lighting design.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Area * Illuminance` | `LuminousFlux` |
| `Illuminance * Area` | `LuminousFlux` |
| `LuminousFlux / Illuminance` | `Area` |

### Defined units

**Unit type:** `IlluminanceUnit`

**Base unit:** `BaseUnit` (`lx`; lux)

**SI base unit:** `SIBaseUnit` (`cd·sr·m⁻²`; candela steradian per meter squared)

Composite factories: `CreateFrom(LuminousIntensityUnit, SolidAngleUnit, LengthUnit)`, `CreateFrom(LuminousIntensityUnit, SolidAngleUnit, AreaUnit)`, `CreateFrom(LuminousFluxUnit, AreaUnit)`, `CreateFrom(LuminousFluxUnit, LengthUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `FootCandle` | `fc` | foot-candle | no |  |
| `Lux` | `lx` | lux | yes |  |
| `Phot` | `ph` | phot | yes |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
