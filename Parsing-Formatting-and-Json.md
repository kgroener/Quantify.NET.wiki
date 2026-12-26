# Parsing, formatting, and JSON

Quantify.NET can read quantities and units from text, format them for display, localize full unit names, and serialize them with `System.Text.Json`.

## Documentation

- [Parsing](Parsing-Formatting-and-Json/Parsing) — `Parse` and `TryParse`, accepted abbreviations and names, composite notation, cultures, and custom units.
- [Parsing options and ambiguous units](Parsing-Formatting-and-Json/Parsing-Options) — immutable `ParsingOptions`, denominator notations, ASCII substitution, and `AmbiguousUnitResolver` presets.
- [Formatting](Parsing-Formatting-and-Json/Formatting) — value and unit format strings, ASCII output, fraction notation, and separator flags.
- [Localization](Parsing-Formatting-and-Json/Localization) — Dutch, German, and French resources, culture fallback, and custom localizers.
- [JSON serialization](Parsing-Formatting-and-Json/Json-Serialization) — register the converters and choose object or string output.

## Quick example

```csharp
using Quantify.NET.Quantities;
using Quantify.NET.Quantities.Units;

Length distance = Length.Parse("5 m");
string display = distance.ToString("F1|af"); // 5.0 m
```

Use abbreviations for reliable interchange. Full unit names are intended for display and are not guaranteed to parse back; see [Parsing](Parsing-Formatting-and-Json/Parsing) and [Formatting](Parsing-Formatting-and-Json/Formatting).
