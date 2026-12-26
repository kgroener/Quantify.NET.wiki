# JSON serialization

Register the `System.Text.Json` converters once on your serializer options:

```csharp
using System.Text.Json;
using Quantify.NET.Quantities;
using Quantify.NET.Quantities.Units;
using Quantify.NET.Serialization;

var options = new JsonSerializerOptions().AddQuantifyConverters();
string json = JsonSerializer.Serialize(Length.Of(5, LengthUnit.Meter), options);
// {"value":5,"unit":"m"}
```

The default object representation is `{"value":5,"unit":"m"}`. For compact string output, pass `QuantityJsonFormat.String` to `AddQuantifyConverters`:

```csharp
var compact = new JsonSerializerOptions()
    .AddQuantifyConverters(QuantityJsonFormat.String);
string compactJson = JsonSerializer.Serialize(
    Length.Of(5, LengthUnit.Meter), compact);
// "5 m"
```

Deserialization accepts both forms regardless of the configured output format. Units are parsed like `Parse` using invariant culture and the default parsing options, so ASCII notation such as `"m/s^2"` works. Unit properties, such as `LengthUnit`, are serialized as their abbreviation.

Invalid JSON input throws `JsonException`. The converter factory handles quantities, and the unit converter factory handles unit properties; both are registered by `AddQuantifyConverters`.

## Related pages

- [Parsing](Parsing) — unit and quantity text parsing used during deserialization.
- [Formatting](Formatting) — the text representation used by compact string output.
- [Getting started](../Getting-Started) — create quantities before serializing them.
