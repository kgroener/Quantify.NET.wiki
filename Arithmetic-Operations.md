# Arithmetic operations

Quantities support addition, subtraction, scalar multiplication and division, and operations between compatible dimensions. The result type is determined by the operation and the quantity types involved.

## Add, subtract, and scale

```csharp
using Quantify.NET.Extensions.Builders;
using Quantify.NET.Quantities;
using Quantify.NET.Quantities.Units;

// Create quantities
Length length1 = 500d.Mile;
Length length2 = 10d.Meter;

// Add and subtract quantities with different units
Length length3 = length1 + length2;
Length length4 = length1 - length2;

// Add a non-absolute temperature difference
Temperature temperature = Temperature.Of(10, TemperatureUnit.DegreesCelsius)
    + TemperatureDifference.Of(32, TemperatureDifferenceUnit.DegreesFahrenheit);

// Multiply or divide by a scalar
Length length5 = length1 * 5;
Length length6 = length1 / 5;

// Scale by a ratio
Length length7 = length1 * 25d.Percent;
Length length8 = length1 / 25d.Percent;
```

Use `TemperatureDifference` for temperature deltas. An absolute `Temperature` and its difference type have different arithmetic behavior; see [Ratios](Quantities-and-Units/Ratios) for the restrictions on scaling reference-point quantities.

## Derive new quantities

Arithmetic between two quantities can produce a new quantity type:

```csharp
Area area = length1 * length2;
Velocity velocity = length1 / Time.Of(10, TimeUnit.Minute);
```

Other examples include `Mass * Acceleration → Force`, `Power / Velocity → Force`, and `Force * Length → Energy` when the corresponding operators are defined for the quantity types.

Dividing two quantities of the same type produces a `Ratio<TValue>`. The units of both operands are retained in the composite ratio unit until the ratio is converted. See [Ratios](Quantities-and-Units/Ratios) for conversion and scaling examples.

## Numeric types

The same operations are available on generic quantities such as `Length<TValue>` when the selected numeric type supports the required operations. Non-generic quantities use `double`; see [Numeric types](Quantities-and-Units/Numeric-Types) for the available representations.

For unit-aware comparisons, see [Comparison](Comparison).
