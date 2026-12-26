# LuminousFlux

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

luminous flux is the measure of the perceived power of light

**SI unit:** `lm`

### Practical use

Use `LuminousFlux` for perceived light output from lamps and light sources.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `LuminousFlux / Area` | `Illuminance` |
| `LuminousFlux / Illuminance` | `Area` |
| `LuminousFlux / LuminousIntensity` | `SolidAngle` |
| `LuminousFlux / SolidAngle` | `LuminousIntensity` |

### Defined units

**Unit type:** `LuminousFluxUnit`

**Base unit:** `BaseUnit` (`lm`; lumen)

**SI base unit:** `SIBaseUnit` (`cd·sr`; candela steradian)

Composite factories: `CreateFrom(LuminousIntensityUnit, SolidAngleUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Lumen` | `lm` | lumen | yes |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
