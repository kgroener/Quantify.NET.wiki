# Power

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Power is the rate at which work is done or energy is transferred.

**SI unit:** `W`

### Practical use

Use `Power` for mechanical and electrical power, energy transfer, and logarithmic power units.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Power * ThermalResistance` | `TemperatureDifference` |
| `Power * Time` | `Energy` |
| `ThermalResistance * Power` | `TemperatureDifference` |
| `Time * Power` | `Energy` |
| `Energy / Power` | `Time` |
| `Power / AngularVelocity` | `Torque` |
| `Power / ElectricCurrent` | `ElectricPotentialDifference` |
| `Power / ElectricPotentialDifference` | `ElectricCurrent` |
| `Power / Force` | `Velocity` |
| `Power / HeatFlux` | `Area` |
| `Power / Intensity` | `Area` |
| `Power / Irradiance` | `Area` |
| `Power / RadiantIntensity` | `SolidAngle` |
| `Power / SolidAngle` | `RadiantIntensity` |
| `Power / Torque` | `AngularVelocity` |
| `Power / Velocity` | `Force` |
| `TemperatureDifference / Power` | `ThermalResistance` |

### Defined units

**Unit type:** `PowerUnit`

**Base unit:** `BaseUnit` (`J·s⁻¹`; joule per second)

**SI base unit:** `SIBaseUnit` (`kg·m²·s⁻³`; kilogram meter squared per second cubed)

Composite factories: `CreateFrom(MassUnit, LengthUnit, TimeUnit)`, `CreateFrom(EnergyUnit, TimeUnit)`, `CreateFrom(ElectricPotentialDifferenceUnit, ElectricCurrentUnit)`, `CreateFrom(ForceUnit, VelocityUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `DecibelMilliwatt` | `dBm` | decibel-milliwatt | no |  |
| `ElectricHorsepower` | `hpE` | electric horsepower | no | alias |
| `ElectricHorsepower` | `hpₑ` | electric horsepower | no |  |
| `Horsepower` | `hp` | horsepower | no |  |
| `MetricHorsepower` | `CP` | metric horsepower | no | alias |
| `MetricHorsepower` | `KM` | metric horsepower | no | alias |
| `MetricHorsepower` | `PS` | metric horsepower | no | alias |
| `MetricHorsepower` | `ch` | metric horsepower | no | alias |
| `MetricHorsepower` | `cv` | metric horsepower | no | alias |
| `MetricHorsepower` | `hk` | metric horsepower | no | alias |
| `MetricHorsepower` | `hpM` | metric horsepower | no | alias |
| `MetricHorsepower` | `hpₘ` | metric horsepower | no |  |
| `MetricHorsepower` | `k` | metric horsepower | no | alias |
| `MetricHorsepower` | `ks` | metric horsepower | no | alias |
| `MetricHorsepower` | `pk` | metric horsepower | no | alias |
| `MetricHorsepower` | `к.с.` | metric horsepower | no | alias |
| `Watt` | `W` | watt | yes |  |

### Non-standard behavior and API

Includes logarithmic units such as `DecibelMilliwatt`; conversions involving these units can be non-linear/affine rather than simple linear factor conversions.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
