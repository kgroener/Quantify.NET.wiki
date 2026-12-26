# Comparison

Quantities can be compared with respect to their units. A quantity expressed in one unit is compared with the same physical amount expressed in another unit.

```csharp
using Quantify.NET.Quantities;
using Quantify.NET.Quantities.Units;

var length1 = Length.Of(5, LengthUnit.Meter);
var length2 = Length.Of(5, LengthUnit.Centi.Meter);

var isLength1GreaterThanLength2 = length1 > length2; // true
var isLength1LessThanLength2 = length1 < length2;    // false
var isLength1EqualToLength2 = length1 == length2;    // false

var isEqual = Length.Of(5, LengthUnit.Centi.Meter)
    == Length.Of(0.05, LengthUnit.Meter);             // true
```

Comparison is type-safe: quantities of different dimensions cannot be compared as though they were the same quantity. Generic quantities such as `Length<TValue>` support the same unit-aware comparisons when their numeric type supports them.

## Equality and ordering

`==` and `!=` use `IsSameAs`: the quantities are converted to a common unit and their values are compared with tolerance. Relational operators use `CompareTo`, which is also unit-aware and tolerance-based.

`Equals` is different: it compares the numeric values with tolerance but also requires the units to be equal. Consequently, two quantities can represent the same physical amount and compare equal with `==` while `Equals` returns `false` because their units differ. Use `IsSameAs` when you want to make that physical-equality intent explicit.

For ratios and dimensionless comparisons, see [Ratios](Quantities-and-Units/Ratios).
