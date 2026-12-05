# Getting started

## Install

Install the NuGet package:

```powershell
dotnet add package Quantify.NET
```

The library project currently targets .NET 10. In code, import the quantity and unit namespaces:

```csharp
using Quantify.NET.Quantities;
using Quantify.NET.Quantities.Units;
```

## Create and convert a quantity

```csharp
Length distance = Length.Of(5, LengthUnit.Meter);
Length inFeet = distance.ConvertTo(LengthUnit.Foot);
```

A quantity has both a numeric value and a unit. The quantity type carries its physical dimension, so a `Length` cannot be passed where a `Mass` is expected.

## Arithmetic

Quantities of the same kind can be added and subtracted, and scalar operations are supported. Operations between dimensions can produce a derived quantity:

```csharp
Length trip = Length.Of(500, LengthUnit.Mile) + Length.Of(10, LengthUnit.Meter);
Area floor = Length.Of(4, LengthUnit.Meter) * Length.Of(3, LengthUnit.Meter);
Velocity speed = Length.Of(100, LengthUnit.Meter) / Time.Of(10, TimeUnit.Second);
```

For temperature arithmetic, use `TemperatureDifference` for deltas rather than treating a difference as an absolute temperature.

## Fluent builders

Add `Quantify.NET.Extensions.Builders` to construct quantities directly from numeric literals:

```csharp
using Quantify.NET.Extensions.Builders;
using Quantify.NET.Quantities;

Length<double> distance = 100d.Kilo.Meter;
Velocity<double> speed = 25d.Meter.Per.Second;
Area<double> area = 12d.Meter.Squared;
```

`Quantity.Of(value, unit)` remains useful when the unit is selected at runtime or when you prefer explicit construction.

See [Quantities and units](Quantities-and-Units) for composition, numeric types, and unit discovery.