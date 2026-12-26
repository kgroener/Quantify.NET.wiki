# Time

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Time is the indefinite continued progress of existence and events that occur in an apparently irreversible succession from the past, through the present, into the future.

**SI unit:** `s`

### Practical use

Use `Time` for durations, intervals, rates, and time-based calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Absackle * Time` | `Absop` |
| `Abseleration * Time` | `Abserk` |
| `Absement * Time` | `Absity` |
| `Abserk * Time` | `Absnap` |
| `Absity * Time` | `Abseleration` |
| `Absnap * Time` | `Absackle` |
| `AbsorbedDoseRate * Time` | `AbsorbedDose` |
| `Acceleration * Time` | `Velocity` |
| `AngularAcceleration * Time` | `AngularVelocity` |
| `AngularFrequency * Time` | `Angle` |
| `AngularVelocity * Time` | `Angle` |
| `Crackle * Time` | `Snap` |
| `ElectricCurrent * Time` | `ElectricCharge` |
| `Energy * Time` | `Action` |
| `Force * Time` | `Impulse` |
| `InformationRate * Time` | `Information` |
| `Jerk * Time` | `Acceleration` |
| `MassFlow * Time` | `Mass` |
| `NormalVolumeFlow * Time` | `NormalVolume` |
| `Pop * Time` | `Crackle` |
| `Power * Time` | `Energy` |
| `Pressure * Time` | `DynamicViscosity` |
| `Radioactivity * Time` | `double` |
| `ReactionRate * Time` | `MolarConcentration` |
| `Snap * Time` | `Jerk` |
| `StandardVolumeFlow * Time` | `StandardVolume` |
| `Time * AbsorbedDoseRate` | `AbsorbedDose` |
| `Time * Acceleration` | `Velocity` |
| `Time * AngularAcceleration` | `AngularVelocity` |
| `Time * AngularFrequency` | `Angle` |
| `Time * AngularVelocity` | `Angle` |
| `Time * Crackle` | `Snap` |
| `Time * ElectricCurrent` | `ElectricCharge` |
| `Time * Energy` | `Action` |
| `Time * Force` | `Impulse` |
| `Time * InformationRate` | `Information` |
| `Time * Jerk` | `Acceleration` |
| `Time * MassFlow` | `Mass` |
| `Time * NormalVolumeFlow` | `NormalVolume` |
| `Time * Pop` | `Crackle` |
| `Time * Power` | `Energy` |
| `Time * Pressure` | `DynamicViscosity` |
| `Time * Radioactivity` | `double` |
| `Time * ReactionRate` | `MolarConcentration` |
| `Time * Snap` | `Jerk` |
| `Time * StandardVolumeFlow` | `StandardVolume` |
| `Time * Velocity` | `Length` |
| `Time * VolumeFlow` | `Volume` |
| `Velocity * Time` | `Length` |
| `VolumeFlow * Time` | `Volume` |
| `Absackle / Time` | `Absnap` |
| `Abseleration / Time` | `Absity` |
| `Absement / Time` | `Length` |
| `Abserk / Time` | `Abseleration` |
| `Absity / Time` | `Absement` |
| `Absnap / Time` | `Abserk` |
| `Absop / Time` | `Absackle` |
| `AbsorbedDose / Time` | `AbsorbedDoseRate` |
| `Acceleration / Time` | `Jerk` |
| `Action / Time` | `Energy` |
| `Angle / Time` | `AngularFrequency` |
| `AngularVelocity / Time` | `AngularAcceleration` |
| `Crackle / Time` | `Pop` |
| `DynamicViscosity / Time` | `Pressure` |
| `ElectricCharge / Time` | `ElectricCurrent` |
| `Energy / Time` | `Power` |
| `Heat / Time` | `Power` |
| `Impulse / Time` | `Force` |
| `Information / Time` | `InformationRate` |
| `Jerk / Time` | `Snap` |
| `Length / Time` | `Velocity` |
| `MagneticFlux / Time` | `ElectricPotentialDifference` |
| `Mass / Time` | `MassFlow` |
| `MolarConcentration / Time` | `ReactionRate` |
| `Momentum / Time` | `Force` |
| `NormalVolume / Time` | `NormalVolumeFlow` |
| `Snap / Time` | `Crackle` |
| `StandardVolume / Time` | `StandardVolumeFlow` |
| `Velocity / Time` | `Acceleration` |
| `Volume / Time` | `VolumeFlow` |
| `Work / Time` | `Power` |

### Defined units

**Unit type:** `TimeUnit`

**Base unit:** `BaseUnit` (`s`; second)

**SI base unit:** `SIBaseUnit` (`s`; second)

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Century` | `century` | century | no |  |
| `Day` | `d` | day | no |  |
| `Decade` | `decade` | decade | no |  |
| `Fortnight` | `fn` | fortnight | no |  |
| `Hour` | `h` | hour | no |  |
| `Minute` | `m` | minute | no |  |
| `Minute` | `min` | minute | no | alias |
| `Month` | `mo` | month | no |  |
| `Second` | `s` | second | yes |  |
| `Week` | `wk` | week | no |  |
| `Year` | `yr` | year | no |  |

### Non-standard behavior and API

The `cs` abbreviation can also mean the standard cup’s ASCII-conditioned form. Use `ParsingOptions` and `AmbiguousUnitResolver` to control ambiguity.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
