# Quantities and units
See the [README](https://github.com/kgroener/Quantify.NET#supported-quantities) for the full list of supported quantities and units.

## Type-safe quantities

Each quantity is a distinct type (`Length`, `Mass`, `Time`, and so on). Units belong to their quantity type (`LengthUnit`, `MassUnit`, etc.), which prevents accidentally assigning a unit from a different dimension.

The library offers a default quantity type and generic forms such as `Length<TValue>`. Generic quantities let an application select its numeric representation; common examples include `float`, `double`, and the library's rational numeric types. 

### Rational numeric types
For high precision calculations, the library provides `Rational32`, `Rational64`, `Rational128` and `Rational256` types, which represent rational numbers as a numerator and denominator in various sizes. They are exact for rational values, but arithmetic can be slower than floating-point types. Use them when precision is more important than speed.

## Convert units

Use `ConvertTo` to express a quantity in another unit of the same quantity:

```csharp
Length meters = Length.Of(5, LengthUnit.Meter);
Length feet = meters.ConvertTo(LengthUnit.Foot);
```

## Compose units

Unit builders create prefixed and composite units. For example, power can be expressed using its base dimensions:

```csharp
Power watts = Power.Of(5, PowerUnit.Kilo.Gram.Meter.Squared.Per.Second.Cubed);
```

With fluent quantity builders, equivalent expressions can start from a numeric value.
Import `Quantify.NET.Extensions.Builders` to construct quantities directly from numeric literals:

```csharp
using Quantify.NET.Extensions.Builders;
using Quantify.NET.Quantities;

Length<double> distance = 100d.Kilo.Meter;
Velocity<double> speed = 25d.Meter.Per.Second;
Area<double> area = 12d.Meter.Squared;
```

Chains spanning more than two dimensions (e.g. Gram.Meter.Per.Second) are only available in the unit's SI base unit and base unit form; any other combination can be built through the unit builders.

## Custom units

A unit type can register a custom unit with `CreateCustomUnit`, providing its name and conversion factor to the base unit. For instance, the README demonstrates `LengthUnit.CreateCustomUnit`. Refer to the API documentation and tests for the exact overload and conversion-factor requirements for the quantity you are extending.

## Inspect and enumerate units

Unit metadata exposes the unit type, dimensions, SI base unit, base unit, and registered units. For example:

```csharp
using Quantify.NET.Quantities.Units;

FrequencyUnit siUnit = FrequencyUnit.SIBaseUnit;
FrequencyUnit baseUnit = FrequencyUnit.BaseUnit;
var registered = FrequencyUnit.AllUnits;
```

`EnumerateUnits()` can also produce prefixed and composite variants. The sequence is lazy and can grow very large, so limit it with operations such as `Take()` or `First()` when exploring it. Use `RegisteredUnits` or `AllUnits` when you only need the finite registered catalog.

# Special unit types
This section describes unit types that have special behavior or require additional considerations.

## Pressure references (absolute, gauge and differential)

Pressures are often measured relative to a reference. `Pressure<TValue, TReference>` stores the reference in the type, so pressures with different references can't be mixed by accident:

|Reference|Postfix|Referenced to|
|---|---|---|
|`Absolute`|`(a)`|A perfect vacuum (0 Pa)|
|`Gauge`|`(g)`|Standard atmospheric pressure (1 atm = 101325 Pa)|
|`Differential`|`(d)`|Another, unknown pressure (a pressure difference)|

Referenced units are created from any `PressureUnit` with the `Absolute()`, `Gauge()`, `Differential()` or `ReferencedTo<TReference>()` extension methods:

```csharp
using Quantify.NET.Quantities;
using Quantify.NET.Quantities.Units;

PressureUnit<Gauge> barGauge = PressureUnit.Bar.Gauge();          // "bar (g)"
PressureUnit<Absolute> pascalAbsolute = PressureUnit.Pascal.Absolute(); // "Pa (a)"
PressureUnit<Differential> barDifferential = PressureUnit.Bar.ReferencedTo<Differential>(); // "bar (d)"
PressureUnit unreferenced = barGauge.BaseForm;                   // PressureUnit.Bar

var tyre = Pressure<double, Gauge>.Of(2.2, PressureUnit.Bar.Gauge());

// Unit conversions keep the reference
Pressure<double, Gauge> tyreInPascal = tyre.ConvertTo(PressureUnit.Pascal.Gauge()); // 220000 Pa (g)

// Differential pressures are the delta type: they can be added to or subtracted from any referenced pressure.
// The result keeps the unit and reference of the left operand.
var drop = Pressure<double, Differential>.Of(30000, PressureUnit.Pascal.Differential());
Pressure<double, Gauge> afterLeak = tyre - drop;                // 1.9 bar (g)

// Casting to an unreferenced Pressure<TValue> ignores the reference pressure, the value is reinterpreted.
var atm = Pressure<double, Gauge>.Of(0, PressureUnit.Bar.Gauge());
Pressure<double> unreferenced = (Pressure<double>)atm;          // 0 bar
```

To convert between references, use the `ConvertTo<TReferenceTo>` method of `Pressure<TValue, TReference>`.

```csharp
var absoluteTyre = tyre.ConvertTo<Absolute>();   // 3.21325 bar (a)
var gaugeTyre = absoluteTyre.ConvertTo<Gauge>(); // 2.2 bar (g)
```

A differential pressure has no known reference, so converting it to or from `Absolute` or `Gauge` throws an `InvalidOperationException`.

## Normal and standard volumes

The volume of a gas depends on its temperature and pressure, so gas volumes and flows are often specified at reference conditions. `NormalVolume` and `StandardVolume` (and the corresponding `NormalVolumeFlow` and `StandardVolumeFlow`) store these conditions in their unit type, `VolumeUnit<TConditions>` and `VolumeFlowUnit<TConditions>`, so they can't be mixed with each other or with an actual `Volume` by accident:

|Conditions|Postfix|ASCII postfix|Temperature|Pressure|
|---|---|---|---|---|
|`NormalConditions`|`ₙ` (subscript n)|`n`|0 °C|1 atm (101325 Pa)|
|`StandardConditions`|`ₛ` (subscript s)|`s`|20 °C|1 atm (101325 Pa)|

Units at conditions are created from any `VolumeUnit` or `VolumeFlowUnit` with the `Normal()`, `Standard()` or `AtConditions<TConditions>()` extension methods:

```csharp
using Quantify.NET.Quantities;
using Quantify.NET.Quantities.Units;

VolumeUnit<NormalConditions> normalCubicMeter = VolumeUnit.SIBaseUnit.Normal();      // "m³ₙ"
VolumeUnit<StandardConditions> standardLiter = VolumeUnit.Liter.Standard();          // "lₛ"
VolumeFlowUnit<NormalConditions> normalCubicMeterPerHour = VolumeFlowUnit.CreateFrom(LengthUnit.Meter, TimeUnit.Hour).Normal(); // "m³ₙ·h⁻¹"
VolumeUnit actual = standardLiter.BaseForm;                                          // VolumeUnit.Liter

var gas = NormalVolume.Parse("1200 m³ₙ");

NormalVolumeFlow flow = gas / Time.Of(4, TimeUnit.Hour);                            // 300 m³ₙ·h⁻¹
NormalVolume perDay = flow * Time.Of(1, TimeUnit.Day);                              // 7200 m³ₙ
Time duration = gas / flow;                                                         // 14400 s

// Converting between normal and standard conditions applies the ideal gas law: V₂ = V₁ · (p₁ / p₂) · (T₂ / T₁)
StandardVolume standard = (StandardVolume)gas;                                      // ≈ 1287.86 m³ₛ
StandardVolumeFlow standardFlow = (StandardVolumeFlow)flow;                         // ≈ 321.97 m³ₛ·h⁻¹
```

The gas flow units of mass flow controllers are available in `NormalVolumeFlowUnits`. Although their names say "standard", they are specified at normal conditions (0 °C and 1 atm), so they are units of `NormalVolumeFlow`:

|Unit|Abbreviation|Equal to|
|---|---|---|
|`NormalVolumeFlowUnits.SCCM`|`sccm`|ccₙ·m⁻¹|
|`NormalVolumeFlowUnits.SLPM`|`slpm`|lₙ·m⁻¹|
|`NormalVolumeFlowUnits.SLM`|`slm`|lₙ·m⁻¹ (alias of `slpm`)|

```csharp
NormalVolumeFlow flow = NormalVolumeFlow.Parse("500 sccm");                         // 500 sccm
NormalVolumeFlow slpm = flow.ConvertTo(NormalVolumeFlowUnits.SLPM);                  // 0.5 slpm
NormalVolume volume = flow * Time.Of(1, TimeUnit.Hour);                             // 30000 ccₙ
```

The plain ASCII postfix can be used instead of the subscript: the units parse from e.g. `m^3n`, `m^3n/h` or `m³s/h`, and the ASCII format (`a`) writes it, e.g. `m^3n.h^-1` (or `m^3n/h` with `af`).

## Ratios

`Ratio` is a dimensionless quantity with its own `RatioUnit`, so it can be converted, compared, parsed and formatted like any other quantity:

|Unit|Abbreviation|Factor|
|---|---|---|
|`RatioUnit.ToOne` (base unit)|`:1`|1|
|`RatioUnit.PerUnit`|`pu`|1|
|`RatioUnit.Percent`|`%`|10^-2|
|`RatioUnit.PerMille`|`‰`|10^-3|
|`RatioUnit.Permyriad`|`‱`|10^-4|
|`RatioUnit.PartsPerMillion`|`ppm`|10^-6|
|`RatioUnit.PartsPerBillion`|`ppb`|10^-9|
|`RatioUnit.PartsPerTrillion`|`ppt`|10^-12|

```csharp
using Quantify.NET.Extensions.Builders;
using Quantify.NET.Quantities;
using Quantify.NET.Quantities.Units;

Ratio share = Ratio.Of(25, RatioUnit.Percent);       // "25 %"
Ratio<double> impurity = 150d.PartsPerMillion;        // "150 ppm"
Ratio odds = Ratio.Of(2, RatioUnit.ToOne);           // "2:1", or "2 to 1" with the "|n" format

Ratio parsed = Ratio.Parse("25 %");
Ratio oddsInPercent = odds.ConvertTo(RatioUnit.Percent); // "200 %"
bool equal = share == Ratio.Of(0.25, RatioUnit.ToOne); // true
```

Dividing two quantities of the same type results in a `Ratio<TValue>` (implicitly convertible to `Ratio`). The units of both operands are kept in the composite ratio unit, so no precision is lost until the ratio is converted:

```csharp
Ratio<double> ratio = Length.Of(1, LengthUnit.Centi.Meter) / Length.Of(2, LengthUnit.Meter); // "0.5 cm/m"

Ratio percentage = ratio.ConvertTo(RatioUnit.Percent);     // "0.5 %"
Ratio toOne = ratio.ConvertTo(RatioUnit.ToOne);            // "0.005:1"

Ratio content = Mass.Of(250, MassUnit.Gram) / Mass.Of(1, MassUnit.Kilo.Gram); // "250 g/kg" (25 %)
```

Quantities can be scaled by multiplying or dividing them by a ratio. The ratio is converted to `RatioUnit.ToOne` and the result keeps the unit of the quantity:

```csharp
Length scaled = Length.Of(10, LengthUnit.Meter) * share;          // "2.5 m"
Length whole = scaled / share;                                    // "10 m"
Mass trace = impurity * Mass.Of(200, MassUnit.Gram);             // "0.03 g"
Length<float> doubledLength = Length<float>.Of(10, LengthUnit.Meter) * Ratio<float>.Of(2, RatioUnit.ToOne); // "20 m"
Ratio compound = share * Ratio.Of(20, RatioUnit.Percent);        // "5 %"
```

Double based quantities accept both `Ratio` and `Ratio<double>`, generic quantities accept `Ratio<TValue>`. Dividing a ratio by a ratio is the division of two quantities of the same type, so it results in a composite ratio (e.g. `%/%`) just like `a / b` above. Quantities relative to a reference point (`Temperature`, `ElectricPotential` and referenced pressures `Pressure<TValue, TReference>`) can't be multiplied or divided by a ratio, because the result would depend on that reference point; scale their difference types (e.g. `TemperatureDifference`) instead.

`ratio.Value` and the explicit `(double)ratio` cast return the value in the ratio's *current* unit (`0.5` for `0.5 cm/m`). Convert to `RatioUnit.ToOne` first when the ratio is needed as a plain number:

```csharp
double factor = (double)share.ConvertTo(RatioUnit.ToOne);   // 0.25
```

> **Migrating from `Quantify.NET.Values.Ratio`**: the former `Ratio<T>` and `Ratio<TQuantity, T>` value types in the `Quantify.NET.Values` namespace are obsolete. They are implicitly convertible from the `Ratio<T>` quantity (converted to `RatioUnit.ToOne`), so existing code like `Ratio<Length, double> r = a / b;` keeps compiling and returns the same value. Note that code using `var r = a / b;` now gets the `Ratio<T>` quantity, whose `Value` is expressed in the composite unit (e.g. `cm/m`).
