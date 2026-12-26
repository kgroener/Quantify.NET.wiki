# Temperature

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Temperature is a physical quantity that quantitatively expresses the attribute of hotness or coldness. It reflects the average kinetic energy of the vibrating and colliding atoms making up a substance.

**SI unit:** `K`

### Practical use

Use `Temperature` for absolute temperature, thermal calculations, and reference-point arithmetic.

### Arithmetic

`Temperature` supports scalar operations and division to `Ratio`. Addition and subtraction use `TemperatureDifference`; absolute temperature is not scaled by a ratio. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Entropy * Temperature` | `Energy` |
| `Temperature * Entropy` | `Energy` |
| `Temperature + TemperatureDifference` | `Temperature` |
| `Temperature - TemperatureDifference` | `Temperature` |
| `Energy / Temperature` | `Entropy` |

### Defined units

**Unit type:** `TemperatureUnit`

**Base unit:** `BaseUnit` (`K`; Kelvin)

**SI base unit:** `SIBaseUnit` (`K`; Kelvin)

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `DegreesCelsius` | `°C` | degree Celsius | no |  |
| `DegreesDelisle` | `°D` | degree Delisle | no |  |
| `DegreesFahrenheit` | `°F` | degree Fahrenheit | no |  |
| `DegreesNewton` | `°N` | degree Newton | no |  |
| `DegreesRankine` | `°R` | degree Rankine | no |  |
| `DegreesRankine` | `°Ra` | degree Rankine | no | alias |
| `DegreesRéaumur` | `°Ré` | degree Réamur | no |  |
| `DegreesRømer` | `°Rø` | degree Rømer | no |  |
| `Kelvin` | `K` | Kelvin | yes |  |

### Non-standard behavior and API

Absolute temperature is distinct from `TemperatureDifference`. Add or subtract a `TemperatureDifference` for deltas; do not treat an absolute temperature as a difference or scale it by a ratio.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
