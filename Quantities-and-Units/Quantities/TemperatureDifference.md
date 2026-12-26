# TemperatureDifference

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

The difference in temperature

**SI unit:** `K`

### Practical use

Use `TemperatureDifference` for temperature deltas without treating them as absolute temperatures.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `HeatCapacity * TemperatureDifference` | `Heat` |
| `TemperatureDifference * HeatCapacity` | `Heat` |
| `Temperature + TemperatureDifference` | `Temperature` |
| `Temperature - TemperatureDifference` | `Temperature` |
| `Heat / TemperatureDifference` | `HeatCapacity` |
| `TemperatureDifference / HeatFlux` | `ThermalInsulance` |
| `TemperatureDifference / Length` | `TemperatureGradient` |
| `TemperatureDifference / Power` | `ThermalResistance` |
| `TemperatureDifference / ThermalInsulance` | `HeatFlux` |
| `TemperatureDifference / ThermalResistance` | `Power` |

### Defined units

**Unit type:** `TemperatureDifferenceUnit`

**Base unit:** `BaseUnit` (`K`; Kelvin)

**SI base unit:** `SIBaseUnit` (`K`; Kelvin)

Composite factories: `CreateFrom(TemperatureUnit)`.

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

This is the delta form of `Temperature`, with `TemperatureDifferenceUnit`. It supports delta-based thermal arithmetic and can be added to or subtracted from `Temperature`.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
