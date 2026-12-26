# Numeric types

Each quantity has a non-generic form and a generic form. For example, `Length` uses `double` values, while `Length<TValue>` lets the application choose the numeric representation.

```csharp
using Quantify.NET.Quantities;
using Quantify.NET.Quantities.Units;

Length defaultLength = Length.Of(100, LengthUnit.Meter);
Length<double> doubleLength = Length<double>.Of(100, LengthUnit.Meter);
Length<float> floatLength = Length<float>.Of(100, LengthUnit.Meter);
```

Generic quantity constraints require a numeric type that supports the operations needed by quantities and unit conversion. The library includes floating-point types and rational numeric types. Use `Cast<TOther>()` to change the backing numeric type while retaining the unit; use `ConvertTo` when the unit should change as well.

## Rational numeric types

For high-precision calculations, the library provides `Rational32`, `Rational64`, `Rational128`, and `Rational256`. These types store a reduced fraction scaled by a binary exponent. Values are exact when they fit the type's representation; otherwise they are approximated by the closest representable fraction, with range saturation and rounding at the limits. Arithmetic can be slower than floating-point types. Use them when precision is more important than speed.

| Numeric type | Typical use |
| --- | --- |
| `float`, `double` | General-purpose calculations and interoperability with .NET numeric APIs |
| `Rational32`, `Rational64` | Rational calculations with smaller numeric components |
| `Rational128`, `Rational256` | Rational calculations with larger numeric components and higher precision |

The [benchmarks](../Benchmarks) compare numeric-type and quantity-arithmetic performance. Benchmark results are machine-specific; choose a backing type based on your precision, range, and performance requirements.

## Related pages

- [Quantities and units](../Quantities-and-Units) — type-safe quantities and conversion.
- [Arithmetic operations](../Arithmetic-Operations) — operations on generic and non-generic quantities.
- [Unit composition](Unit-Composition) — units used by generic quantities.
