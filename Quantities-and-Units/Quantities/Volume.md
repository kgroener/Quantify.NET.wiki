# Volume

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Base form

Volume is the quantity that expresses the three-dimensional space occupied by a substance or enclosed by a surface.

**SI unit:** `m^3`

### Practical use

Use `Volume` for capacity, displacement, and three-dimensional space.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Density * Volume` | `Mass` |
| `ElectricChargeDensity * Volume` | `ElectricCharge` |
| `EnergyDensity * Volume` | `Energy` |
| `Magnetization * Volume` | `MagneticMoment` |
| `MolarConcentration * Volume` | `AmountOfSubstance` |
| `Pressure * Volume` | `Energy` |
| `Volume * Density` | `Mass` |
| `Volume * ElectricChargeDensity` | `ElectricCharge` |
| `Volume * EnergyDensity` | `Energy` |
| `Volume * Magnetization` | `MagneticMoment` |
| `Volume * MolarConcentration` | `AmountOfSubstance` |
| `Volume * Pressure` | `Energy` |
| `VolumeConcentration * Volume` | `Volume` |
| `AmountOfSubstance / Volume` | `MolarConcentration` |
| `ElectricCharge / Volume` | `ElectricChargeDensity` |
| `Energy / Volume` | `EnergyDensity` |
| `MagneticMoment / Volume` | `Magnetization` |
| `Mass / Volume` | `Density` |
| `Volume / Area` | `Length` |
| `Volume / Length` | `Area` |
| `Volume / Time` | `VolumeFlow` |
| `Volume / VolumeFlow` | `Time` |

### Defined units

**Unit type:** `VolumeUnit`

**Base unit:** `BaseUnit` (`m³`; cubic meter)

**SI base unit:** `SIBaseUnit` (`m³`; cubic meter)

Composite factories: `CreateFrom(LengthUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Bushel` | `US bu` | US bushel | no | alias |
| `Bushel` | `bu` | imperial bushel | no |  |
| `CubicCentimeter` | `cc` | cubic centimeter | no |  |
| `Cup` | `US c` | US cup | no | alias |
| `Cup` | `c` | cup | no |  |
| `Cup` | `c (imperial)` | imperial cup | no | alias |
| `DryBarrel` | `bbl (dry)` | barrel (dry) | no |  |
| `DryGallon` | `US gal (dry)` | US gallon (dry) | no |  |
| `DryPint` | `US pt (dry)` | US pint (dry) | no |  |
| `DryQuart` | `US qt (dry)` | US quart (dry) | no |  |
| `FluidDram` | `US fl dr` | US fluid dram | no | alias |
| `FluidDram` | `fl dr` | fluid dram | no |  |
| `FluidOunce` | `US fl oz` | US fluid ounce | no | alias |
| `FluidOunce` | `fl oz` | imperial fluid ounce | no |  |
| `Gallon` | `gal` | gallon | no |  |
| `Gill` | `US gi` | US gill | no | alias |
| `Gill` | `gi` | imperial gill | no |  |
| `Hogshead` | `hogshead` | hogshead | no |  |
| `LiquidBarrel` | `bbl (liquid)` | barrel (liquid) | no |  |
| `LiquidGallon` | `US gal (liquid)` | US gallon (liquid) | no |  |
| `LiquidPint` | `US pt (liquid)` | US pint (liquid) | no |  |
| `LiquidQuart` | `US qt (liquid)` | US quart (liquid) | no |  |
| `Liter` | `L` | liter | yes | alias |
| `Liter` | `l` | liter | yes |  |
| `Minim` | `US min` | US minim | no | alias |
| `Minim` | `min` | imperial minim | no |  |
| `OilBarrel` | `bbl (oil)` | barrel (oil) | no |  |
| `Peck` | `US pk` | US peck | no | alias |
| `Peck` | `pk` | imperial peck | no |  |
| `Pint` | `pt` | pint | no |  |
| `Quart` | `qt` | quart | no |  |
| `Tablespoon` | `US tbsp` | US tablespoon | no | alias |
| `Tablespoon` | `tbsp` | tablespoon | no |  |
| `Tablespoon` | `tbsp (imperial)` | imperial tablespoon | no | alias |
| `Teaspoon` | `US tsp` | US teaspoon | no | alias |
| `Teaspoon` | `tsp` | teaspoon | no |  |
| `Teaspoon` | `tsp (imperial)` | imperial teaspoon | no | alias |

For each base `VolumeUnit`, `Normal()` and `Standard()` create conditioned variants with `ₙ`/`n` or `ₛ`/`s` postfixes. `AtConditions<TConditions>()` supports custom conditions.

### Non-standard behavior and API

Conditioned forms use `VolumeUnit<TConditions>`. `Normal()` and `Standard()` create normal and standard units; conversion between conditions applies the ideal gas law. See [Normal and standard volumes](../Normal-and-Standard-Volumes).

## Normal volume

Normal volume is the volume of a gas at normal conditions (0 °C and 1 atm), see normal and standard volumes.

**SI unit:** `m^3ₙ`

### Practical use

Use `NormalVolume` for gas volumes specified at normal conditions.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `NormalVolume / NormalVolumeFlow` | `Time` |
| `NormalVolume / Time` | `NormalVolumeFlow` |

### Defined units

**Unit type:** `VolumeUnit<NormalConditions>`

**Base form base unit:** `BaseUnit` (`m³`; cubic meter)

**Base form SI base unit:** `SIBaseUnit` (`m³`; cubic meter)

Composite factories: `CreateFrom(LengthUnit)`.

The declared units are the same base units listed on the base-form section; conditioned or referenced forms add their postfix/reference metadata.

For each base `VolumeUnit`, `Normal()` and `Standard()` create conditioned variants with `ₙ`/`n` or `ₛ`/`s` postfixes. `AtConditions<TConditions>()` supports custom conditions.

### Non-standard behavior and API

Uses `VolumeUnit<NormalConditions>` (0 °C and 1 atm). The unit carries the `ₙ`/`n` condition postfix; conversion to standard volume applies the ideal gas law.

## Standard volume

Standard volume is the volume of a gas at standard conditions (20 °C and 1 atm), see normal and standard volumes.

**SI unit:** `m^3ₛ`

### Practical use

Use `StandardVolume` for gas volumes specified at standard conditions.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `StandardVolume / StandardVolumeFlow` | `Time` |
| `StandardVolume / Time` | `StandardVolumeFlow` |

### Defined units

**Unit type:** `VolumeUnit<StandardConditions>`

**Base form base unit:** `BaseUnit` (`m³`; cubic meter)

**Base form SI base unit:** `SIBaseUnit` (`m³`; cubic meter)

Composite factories: `CreateFrom(LengthUnit)`.

The declared units are the same base units listed on the base-form section; conditioned or referenced forms add their postfix/reference metadata.

For each base `VolumeUnit`, `Normal()` and `Standard()` create conditioned variants with `ₙ`/`n` or `ₛ`/`s` postfixes. `AtConditions<TConditions>()` supports custom conditions.

### Non-standard behavior and API

Uses `VolumeUnit<StandardConditions>` (20 °C and 1 atm). The unit carries the `ₛ`/`s` condition postfix; conversion to normal volume applies the ideal gas law.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
