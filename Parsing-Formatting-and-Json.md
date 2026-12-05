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

### Custom localizers

To add or replace a language in your own application, register a localizer for a culture via `UnitFormatInfo.Register`; this takes precedence over the built-in resource files, and `UnitFormatInfo.Unregister` removes it again. 
The easiest way to add a localizer is by creating a custom resource file and passing it to `DefaultUnitNameLocalizer.FromResource`,
Alternatively, you can implement your own localizer by subclassing `UnitNameLocalizer` or implementing `IUnitNameLocalizer` directly. The following example shows how to derive from `UnitNameLocalizer`. 
It builds names from the structure of each unit (`IUnit.NameParts`), so you only translate the declared units and the prefixes; prefixed and composite units (e.g. `kilometer per hour`) are composed automatically. 
Everything that is not overridden falls back to English:

```csharp
sealed class SpanishUnitNames : UnitNameLocalizer
{
    // Declared units are identified by a stable key: "{UnitType}.{Property}", e.g. "LengthUnit.Meter"
    protected override bool TryGetDeclaredName(string key, [NotNullWhen(true)] out string? name)
    {
        name = key switch
        {
            "TimeUnit.Second" => "segundo",
            "TimeUnit.Hour" => "hora",
            _ => null
        };
        return name is not null;
    }

    // Grammar of composite units: the word for "per" and powers written after ("squared") or before ("cubic") the unit
    protected override string PerWord => "por";
    protected override string GetPowerSuffix(uint power) => power == 2 ? "al cuadrado" : $"a la potencia {power}";
}

UnitFormatInfo.Register(new CultureInfo("es"), new SpanishUnitNames());

acceleration.ToString("|n", new CultureInfo("es-ES")); // "9,81 meter por segundo al cuadrado"
```

Override `GetPrefixName` to translate metric and binary prefixes (`kilo`, `kibi`, ...), `GetPrefixedName` or `GetTermName` to change how prefixes and powers are combined with a unit, or `GetCompositeName` for a completely different word order. For full control, implement `IUnitNameLocalizer` directly. `IUnit.NameParts` describes each name as a `SimpleUnitName` (declared or custom unit, with its key), a `PrefixedUnitName` (prefix + unit) or a `CompositeUnitName` (units with their powers, negative in the denominator).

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