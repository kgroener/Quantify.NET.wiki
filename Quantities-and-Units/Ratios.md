# Ratios

`Ratio` is a dimensionless quantity with its own `RatioUnit`, so it can be converted, compared, parsed and formatted like any other quantity:

| Unit | Abbreviation | Factor |
| --- | --- | --- |
| `RatioUnit.ToOne` (base unit) | `:1` | 1 |
| `RatioUnit.PerUnit` | Empty canonical abbreviation; `pu` is an alias | 1 |
| `RatioUnit.Percent` | `%` | 10^-2 |
| `RatioUnit.PerMille` | `‰` | 10^-3 |
| `RatioUnit.Permyriad` | `‱` | 10^-4 |
| `RatioUnit.PartsPerMillion` | `ppm` | 10^-6 |
| `RatioUnit.PartsPerBillion` | `ppb` | 10^-9 |
| `RatioUnit.PartsPerTrillion` | `ppt` | 10^-12 |

`RatioUnit.PerUnit` has an empty canonical abbreviation and can also be parsed from an empty string. `pu` and `per unit` are aliases. `RatioUnit.ToOne` uses `:1` and omits the value separator when formatting.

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

Double-based quantities accept both `Ratio` and `Ratio<double>`; generic quantities accept `Ratio<TValue>`. Dividing a ratio by a ratio is the division of two quantities of the same type, so it results in a composite ratio (e.g. `%/%`) just like `a / b` above. Quantities relative to a reference point (`Temperature`, `ElectricPotential` and referenced pressures `Pressure<TValue, TReference>`) cannot be multiplied or divided by a ratio, because the result would depend on that reference point; scale their difference types (e.g. `TemperatureDifference`) instead.

`ratio.Value` and the explicit `(double)ratio` cast return the value in the ratio's *current* unit (`0.5` for `0.5 cm/m`). Convert to `RatioUnit.ToOne` first when the ratio is needed as a plain number:

```csharp
double factor = (double)share.ConvertTo(RatioUnit.ToOne);   // 0.25
```

> **Migrating from `Quantify.NET.Values.Ratio`**: the former `Ratio<T>` and `Ratio<TQuantity, T>` value types in the `Quantify.NET.Values` namespace are obsolete. They are implicitly convertible from the `Ratio<T>` quantity (converted to `RatioUnit.ToOne`), so existing code like `Ratio<Length, double> r = a / b;` keeps compiling and returns the same value. Note that code using `var r = a / b;` now gets the `Ratio<T>` quantity, whose `Value` is expressed in the composite unit (e.g. `cm/m`).

## Related pages

- [Arithmetic operations](../Arithmetic-Operations) — scalar and derived-quantity arithmetic.
- [Comparison](../Comparison) — unit-aware quantity comparison.
- [Parsing](../Parsing-Formatting-and-Json/Parsing) — parsing ratio units and quantities.
