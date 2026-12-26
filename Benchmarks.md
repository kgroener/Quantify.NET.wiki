# Benchmarks

These results come from `Benchmarks/Quantify.NET.Benchmarks` in the source repository. See the [repository guide](Repository-Guide) for the benchmark project and build commands. Results are machine-specific; use them to compare scenarios rather than as fixed performance guarantees.

``` ini
BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.9911/25H2/2025Update/HudsonValley2)
Intel Core Ultra 7 255H 2.00GHz, 1 CPU, 16 logical and 16 physical cores
.NET SDK 11.0.100
  [Host]     : .NET 10.0.15 (10.0.15, 10.0.1526.53008), X64 RyuJIT x86-64-v3
  DefaultJob : .NET 10.0.15 (10.0.15, 10.0.1526.53008), X64 RyuJIT x86-64-v3
```

## Numeric types (mean time / allocated)

| Method     | double   | Rational32 | Rational64 | Rational128 | Rational256 |
|----------- |---------:|-----------:|-----------:|------------:|------------:|
| Add        | 0.43 ns  | 26.98 ns   | 26.96 ns   | 26.25 ns    | 33.48 ns    |
| Multiply   | 0.44 ns  | 214.33 ns / 46 B | 345.06 ns / 271 B | 949.28 ns | 230.46 ns |
| Divide     | 0.82 ns  | 184.66 ns / 37 B | 289.87 ns / 234 B | 165.95 ns / 39 B | 229.72 ns |
| Compare    | 0.45 ns  | 24.33 ns   | 24.09 ns   | 25.24 ns    | 41.94 ns    |
| FromDouble | 0.27 ns  | 452.04 ns / 492 B | 355.50 ns / 273 B | 78.13 ns | 82.81 ns |
| ToDouble   | 0.36 ns  | 14.06 ns   | 14.59 ns   | 24.49 ns / 64 B | 34.13 ns / 64 B |
| Format     | 96.07 ns / 64 B | 236.13 ns / 51 B | 603.60 ns / 64 B | 3,024.79 ns / 2480 B | 3,155.27 ns / 2480 B |

Values without an allocation have no heap allocations.

## Quantity backing types (mean time / allocated)

| Method          | double   | float    | Rational64 | Rational128 |
|---------------- |---------:|---------:|-----------:|------------:|
| Add_SameUnit    | 2.43 ns  | 2.80 ns  | 150.9 ns   | 226.4 ns    |
| Add_MixedUnit   | 2.91 ns  | 2.99 ns / 32 B | 567.3 ns / 32 B | 1,733.4 ns |
| ConvertTo       | 2.33 ns  | 2.40 ns / 32 B | 301.0 ns / 32 B | 520.9 ns   |
| Multiply_ToArea | 3.06 ns  | 3.28 ns / 32 B | 597.0 ns / 32 B | 1,776.9 ns |
| Compare         | 6.52 ns  | 7.54 ns  | 708.3 ns / 185 B | 1,882.4 ns / 277 B |

## Quantity arithmetic (mean time, grouped by operation)

| Method                | Category    | Mean      | Allocated |
|---------------------- |------------ |----------:|----------:|
| Add_Double            | Add         | 0.46 ns   | -         |
| Add_SameUnit          | Add         | 1.46 ns   | -         |
| Add_MixedUnit         | Add         | 1.98 ns   | -         |
| Subtract_Double       | Subtract    | 0.46 ns   | -         |
| Subtract_MixedUnit    | Subtract    | 1.91 ns   | -         |
| MultiplyScalar_Double | Scalar      | 0.47 ns   | -         |
| MultiplyScalar        | Scalar      | 0.57 ns   | -         |
| Divide_Double         | NewQuantity | 0.92 ns   | -         |
| LengthTimesLength     | NewQuantity | 2.14 ns   | -         |
| MassDividedByVolume   | NewQuantity | 15.44 ns  | -         |

All quantity arithmetic is allocation-free, typically within 2-4x of the raw primitive (`double`) operation.

## Quantity comparison (mean time)

| Method           | Same unit | Mixed units |
|----------------- |----------:|------------:|
| LessThan_Double  | 0.59 ns   | 0.61 ns     |
| LessThan         | 4.30 ns   | 5.25 ns     |
| Equality         | 8.66 ns   | 11.89 ns    |
| CompareTo        | 3.12 ns   | 5.47 ns     |

## Composite unit creation (mean time / allocated)

| Method             | Mean     | Allocated |
|------------------- |---------:|----------:|
| Fluent_Density     | 82.4 ns  | 272 B     |
| Fluent_Power       | 88.1 ns  | 464 B     |
| CreateFrom_Density | 8.1 ns   | -         |
| CreateFrom_Pop     | 7.8 ns   | -         |


## Unit conversion (`ConvertUnit`, mean time)

| Quantity                    | Simple   | Prefixed | Composite | Mixed    |
|---------------------------- |---------:|---------:|----------:|---------:|
| Density                     | 2.22 ns  | 2.22 ns  | 7.35 ns   | 7.41 ns  |
| ElectricPotentialDifference | 7.01 ns  | 11.13 ns | 8.15 ns   | 8.53 ns  |
| Mass                        | 7.40 ns  | 10.75 ns | 2.25 ns   | 10.31 ns |
| Pop                         | 2.22 ns  | 2.20 ns  | 7.63 ns   | 7.24 ns  |
| Power                       | 10.05 ns | 841.9 ns / 1230 B | 7.99 ns | 115.1 ns / 155 B |

All linear conversions are allocation-free and run in single-digit nanoseconds. `Power`'s `Prefixed` and
`Mixed` cases involve a non-linear (affine) conversion step, which allocates.

## Unit conversion linearity (mean time / allocated)

| Method              | Mean         | Allocated |
|-------------------- |-------------:|----------:|
| ConvertTo_Linear    | 1.58 ns      | -         |
| ConvertTo_NonLinear | 11,871.2 ns  | 15,246 B  |

Linear conversions (the overwhelming majority of unit conversions) are ~7,500x faster than non-linear/affine
ones, which require building an intermediate composite expression.

## Unit parsing (`ParseUnit`, mean time / allocated)

| Unit                            | Simple           | Prefixed         | Composite        | Mixed            |
|-------------------------------- |-----------------:|-----------------:|------------------:|------------------:|
| DensityUnit                     | 199.6 ns / 88 B   | 197.9 ns / 88 B   | 9,418.1 ns / 2096 B | 9,808.3 ns / 2096 B |
| ElectricPotentialDifferenceUnit | 33.0 ns / -       | 645.1 ns / -      | 6,349.3 ns / 1574 B | 5,902.0 ns / 1444 B |
| MassUnit                        | 55.2 ns / -       | 676.3 ns / -      | 324.5 ns / -       | 676.4 ns / -       |
| PopUnit                         | 195.5 ns / 88 B   | 193.0 ns / 88 B   | 6,561.7 ns / 2040 B | 6,540.8 ns / 2040 B |
| PowerUnit                       | 237.8 ns / 171 B  | 850.0 ns / 384 B  | 7,011.6 ns / 2757 B | 6,622.3 ns / 2449 B |

## Quantity parsing (`Parse`, mean time)

| Quantity | Culture   | Simple   | Prefixed   | Composite   | Mixed      |
|--------- |---------- |---------:|-----------:|------------:|-----------:|
| Density  | invariant | 563.2 ns | 565.5 ns   | 5,904.8 ns  | 6,052.1 ns |
| Density  | nl-NL     | 572.6 ns | 598.7 ns   | 6,305.4 ns  | 6,211.7 ns |
| Density  | de-DE     | 416.6 ns | 422.2 ns   | 4,332.2 ns  | 4,268.5 ns |
| Density  | fr-FR     | 408.3 ns | 555.9 ns   | 6,009.7 ns  | 6,011.9 ns |
| Length   | invariant | 242.0 ns | 1,088.5 ns | 62.1 ns     | 848.1 ns   |
| Length   | nl-NL     | 249.4 ns | 1,072.7 ns | 59.6 ns     | 835.5 ns   |
| Length   | de-DE     | 249.6 ns | 1,103.3 ns | 61.5 ns     | 868.5 ns   |
| Length   | fr-FR     | 248.3 ns | 1,065.0 ns | 61.4 ns     | 837.9 ns   |
| Mass     | invariant | 90.6 ns  | 712.6 ns   | 353.9 ns    | 683.8 ns   |
| Mass     | nl-NL     | 93.0 ns  | 724.0 ns   | 509.8 ns    | 960.9 ns   |
| Mass     | de-DE     | 90.1 ns  | 742.1 ns   | 357.1 ns    | 699.3 ns   |
| Mass     | fr-FR     | 91.6 ns  | 730.0 ns   | 362.9 ns    | 689.6 ns   |
| Power    | invariant | 372.0 ns | 1,264.8 ns | 11,310.9 ns | 9,879.2 ns |
| Power    | nl-NL     | 260.3 ns | 905.0 ns   | 7,597.8 ns  | 6,625.5 ns |
| Power    | de-DE     | 366.9 ns | 1,239.7 ns | 7,750.6 ns  | 6,750.7 ns |
| Power    | fr-FR     | 269.1 ns | 882.4 ns   | 7,789.8 ns  | 6,650.3 ns |

Parsing is allocation-free. The culture only affects number parsing (unit abbreviations are culture-invariant),
so the differences between cultures are mostly run-to-run variance of the randomly selected input units.

## Span-based parsing (mean time)

| Method                   | Category         | Mean     | Ratio vs. string |
|------------------------- |----------------- |---------:|------------------:|
| Quantity_Parse_String    | QuantityParse    | 56.8 ns  | 1.00              |
| Quantity_Parse_Span      | QuantityParse    | 58.0 ns  | 1.02              |
| Quantity_TryParse_String | QuantityTryParse | 51.0 ns  | 1.00              |
| Quantity_TryParse_Span   | QuantityTryParse | 44.0 ns  | 0.86              |
| Unit_Parse_String        | UnitParse        | 8.0 ns   | 1.00              |
| Unit_Parse_Span          | UnitParse        | 15.1 ns  | 1.89              |
| Unit_TryParse_String     | UnitTryParse     | 7.2 ns   | 1.00              |
| Unit_TryParse_Span       | UnitTryParse     | 7.1 ns   | 0.99              |

## Quantity formatting (mean time / allocated, `Length`, simple unit)

| Format       | ToString         | Interpolated  | TryFormat (span) |
|------------- |-----------------:|--------------:|------------------:|
| (default)    | 93.8 ns / 66 B    | 90.9 ns / 66 B  | 80.6 ns / -       |
| `{V:F1} {U}` | 518.7 ns / 1621 B | 90.9 ns / 66 B  | 529.5 ns / 1669 B |
| `{V} {U:n}`  | 554.5 ns / 1735 B | 94.4 ns / 66 B  | 559.7 ns / 1775 B |
| `\|f`        | 104.2 ns / 90 B   | 90.7 ns / 66 B  | 87.3 ns / -       |
| `F1`         | 68.4 ns / 42 B    | 91.3 ns / 66 B  | 59.1 ns / -       |
| `F1\|af`     | 158.6 ns / 106 B  | 110.7 ns / 66 B | 93.1 ns / -       |

## Localized unit names (`n` format, `PowerUnit`, mean time / allocated)

| Culture   | Method                      | Simple           | Prefixed         | Composite         | Mixed             |
|---------- |---------------------------- |-----------------:|-----------------:|------------------:|------------------:|
| invariant | `unit.ToString("n")`        | 4.2 ns / -       | 4.2 ns / -       | 4.3 ns / -        | 4.3 ns / -        |
| invariant | `quantity.ToString("\|n")`  | 100.4 ns / 117 B | 99.8 ns / 104 B  | 113.8 ns / 148 B  | 112.0 ns / 143 B  |
| nl-NL     | `unit.ToString("n")`        | 14.4 ns / -      | 50.3 ns / 133 B  | 236.0 ns / 819 B  | 198.3 ns / 688 B  |
| nl-NL     | `quantity.ToString("\|n")`  | 109.2 ns / 126 B | 144.7 ns / 237 B | 503.8 ns / 1394 B | 436.0 ns / 1155 B |
| de-DE     | `unit.ToString("n")`        | 14.3 ns / -      | 51.3 ns / 164 B  | 246.3 ns / 904 B  | 209.7 ns / 761 B  |
| de-DE     | `quantity.ToString("\|n")`  | 107.5 ns / 125 B | 144.0 ns / 268 B | 505.4 ns / 1424 B | 406.6 ns / 1182 B |
| fr-FR     | `unit.ToString("n")`        | 14.2 ns / -      | 47.2 ns / 133 B  | 209.6 ns / 776 B  | 178.5 ns / 656 B  |
| fr-FR     | `quantity.ToString("\|n")`  | 109.5 ns / 115 B | 140.0 ns / 237 B | 406.4 ns / 1185 B | 369.5 ns / 1003 B |

The invariant culture returns the stored English name. Other cultures look up simple unit names in their
resources, and compose prefixed and composite names from their parts on each call.

## JSON serialization (mean time / allocated)

| Method             | Object format            | String format            |
|------------------- |-------------------------:|-------------------------:|
| Serialize_Single   | 189.1 ns / 104 B         | 146.0 ns / 136 B         |
| Deserialize_Single | 1,028.7 ns / 96 B        | 798.6 ns / 64 B          |
| Serialize_Array    | 15,907.5 ns / 11288 B    | 14,723.0 ns / 15544 B    |
| Deserialize_Array  | 353,653.3 ns / 103536 B  | 325,231.0 ns / 100688 B  |

## Cold start (mean time)

| Scenario            | Mean     |
|-------------------- |---------:|
| ConvertTo           | 15.37 ms |
| ParseQuantity       | 20.88 ms |
| Units_Length        | 29.38 ms |
| FluentCompositeUnit | 36.37 ms |
| ParseUnit_Composite | 40.88 ms |
| Units_Power         | 50.76 ms |
| FormatLocalizedName | 92.28 ms |

`FormatLocalizedName` formats `5 km` with its German name, which includes loading the `de-DE` culture data and the embedded unit name resources.
