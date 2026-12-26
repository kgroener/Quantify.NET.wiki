# LuminousIntensity

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Luminous intensity is a measure of the wavelength-weighted power emitted by a light source in a particular direction per unit solid angle, based on the luminosity function, a standardized model of the sensitivity of the human eye.

**SI unit:** `cd`

### Practical use

Use `LuminousIntensity` for perceived light emitted in a direction.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `LuminousIntensity * SolidAngle` | `LuminousFlux` |
| `SolidAngle * LuminousIntensity` | `LuminousFlux` |
| `LuminousFlux / LuminousIntensity` | `SolidAngle` |

### Defined units

**Unit type:** `LuminousIntensityUnit`

**Base unit:** `BaseUnit` (`cd`; candela)

**SI base unit:** `SIBaseUnit` (`cd`; candela)

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Candela` | `cd` | candela | yes |  |
| `Candlepower` | `cp` | candlepower | yes |  |
| `Hefnerkerze` | `HK` | hefnekerze | yes |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
