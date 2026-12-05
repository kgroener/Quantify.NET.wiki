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

## Referenced pressures

Pressure values can be referenced to different baselines. Quantify.NET models the reference in the type parameter of `Pressure<TValue, TReference>`, helping prevent accidental mixing of absolute, gauge, and differential values.

| Reference | Unit postfix | Reference point |
| --- | --- | --- |
| `Absolute` | `(a)` | Perfect vacuum (0 Pa) |
| `Gauge` | `(g)` | Standard atmospheric pressure (101325 Pa) |
| `Differential` | `(d)` | A pressure difference with no known absolute reference |

Create referenced units with `Absolute()`, `Gauge()`, `Differential()`, or `ReferencedTo<TReference>()`:

```csharp
using Quantify.NET.Quantities;
using Quantify.NET.Quantities.Units;

var tyre = Pressure<double, Gauge>.Of(2.2, PressureUnit.Bar.Gauge());
Pressure<double, Gauge> inPascals = tyre.ConvertTo(PressureUnit.Pascal.Gauge());
```

Conversions between reference types use `ConvertTo<TReferenceTo>()`:

```csharp
var absolute = tyre.ConvertTo<Absolute>();
var gauge = absolute.ConvertTo<Gauge>();
```

Differential pressure represents a delta and can be added to or subtracted from a referenced pressure; the result retains the reference and unit of the left operand. A differential pressure cannot be converted to or from absolute or gauge pressure because its reference is unknown; such a conversion throws `InvalidOperationException`.

Casting a referenced pressure to the unreferenced `Pressure<TValue>` discards the reference and reinterprets the value; it does not apply an atmospheric-pressure offset.