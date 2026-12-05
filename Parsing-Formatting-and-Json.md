# Parsing, formatting, and JSON

## Parse quantities and units

Use `Parse` to read a quantity or a unit:

```csharp
using Quantify.NET.Quantities;
using Quantify.NET.Quantities.Units;

Length distance = Length.Parse("5 m");
LengthUnit centimeters = LengthUnit.Parse("cm");
PowerUnit power = PowerUnit.Parse("kg·m²·s⁻³");
```

`TryParse` is available for input that may be invalid. Parsing supports abbreviations, declared English unit names, metric-prefixed variants, and registered custom units. Composite abbreviations may use separators such as a middle dot, period, asterisk, or multiplication sign, and powers can be written with superscripts or `^` notation.

Names are case-sensitive and use the provided culture (or current culture if omitted). Localized display names and arbitrary composite-name phrases are not guaranteed to parse. Abbreviations are the most reliable form for interchange.

## Format quantities

Quantities and units implement `IFormattable`. The default output uses the numeric value and unit abbreviation. A format can combine a numeric format and a unit format:

```csharp
var acceleration = Acceleration.Of(9.81, AccelerationUnit.Meter.Per.Second.Squared);

string rounded = acceleration.ToString("{V:F1} {U}");
string ascii = acceleration.ToString("F1|af");
string named = acceleration.ToString("{V} {U:n}");
```

The unit-format flags include:

| Flag | Meaning |
| --- | --- |
| `u` | Abbreviation (default) |
| `n` | Full unit name |
| `a` | ASCII-friendly powers and separators |
| `f` | Fraction-style denominator notation |
| `*` | Use `*` between unit factors |

Flags can be combined, for example `af`. The `n` format is intended for display; it is not guaranteed to round-trip through parsing.

## Localized names

Full unit names can be localized for Dutch (`nl`), German (`de`), and French (`fr`) using built-in resources. The format provider determines the culture; `UnitFormatInfo.Register` can register or override a localizer for an application. Abbreviations remain culture-independent. See the repository README for custom-localizer examples.

## JSON serialization

Register the System.Text.Json converters on your serializer options:

```csharp
using System.Text.Json;
using Quantify.NET.Quantities;
using Quantify.NET.Quantities.Units;
using Quantify.NET.Serialization;

var options = new JsonSerializerOptions().AddQuantifyConverters();
string json = JsonSerializer.Serialize(Length.Of(5, LengthUnit.Meter), options);
```

The default object representation is `{"value":5,"unit":"m"}`. For compact string output, pass `QuantityJsonFormat.String` to `AddQuantifyConverters`; the serialized value is then `"5 m"`. Deserialization accepts both forms regardless of output configuration. Invalid JSON input throws `JsonException`.