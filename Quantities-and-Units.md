# Quantities and units

## Type-safe quantities

Each quantity is a distinct type (`Length`, `Mass`, `Time`, and so on). Units belong to their quantity type (`LengthUnit`, `MassUnit`, etc.), which prevents accidentally assigning a unit from a different dimension.

The library offers a default quantity type and generic forms such as `Length<TValue>`. Generic quantities let an application select its numeric representation; common examples include `float`, `double`, and the library's rational numeric types. See the [README](https://github.com/kgroener/Quantify.NET#supported-quantities) for the full list of supported quantities and units.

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

With fluent quantity builders, equivalent expressions can start from a numeric value; see [Getting started](Getting-Started).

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