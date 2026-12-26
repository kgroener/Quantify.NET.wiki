# Localized unit names

The format provider determines the language of full unit names (`n`); abbreviations are culture-independent and never localized.

The localizer for a culture is resolved as follows:

1. A `UnitFormatInfo` passed as the format provider, or returned by its `GetFormat`, is used as is.
2. Otherwise a localizer registered via `UnitFormatInfo.Register` for the culture, or for the nearest parent culture, is used.
3. Otherwise `DefaultUnitNameLocalizer.ForCulture` provides built-in names from the resource file of the culture, or of the nearest parent culture that has one (for example, `nl-BE` uses `nl`).
4. Without a resource file, and always for `CultureInfo.InvariantCulture`, the built-in English names are used.

Built-in languages are Dutch (`nl`), German (`de`), and French (`fr`). Translation errors can be reported through the repository:

| Culture | Resource file | Example |
| --- | --- | --- |
| `nl` or derived cultures such as `nl-NL` and `nl-BE` | `nl.resx` | `kilometer per uur`, `meter per seconde kwadraat`, `kubieke meter`, `kilo-ohm` |
| `de` or derived cultures such as `de-DE`, `de-AT`, and `de-CH` | `de.resx` | `Kilometer pro Stunde`, `Meter pro Sekunde zum Quadrat`, `Kubikmeter`, `Newtonmeter` |
| `fr` or derived cultures such as `fr-FR`, `fr-BE`, and `fr-CA` | `fr.resx` | `kilomètre par heure`, `mètre par seconde au carré`, `mètre cube`, `newton-mètre` |

```csharp
using System.Globalization;
using Quantify.NET.Globalization;
using Quantify.NET.Quantities;
using Quantify.NET.Quantities.Units;

var acceleration = Acceleration.Of(9.81, AccelerationUnit.Meter.Per.Second.Squared);
acceleration.ToString("|n", new CultureInfo("nl-NL"));       // "9,81 meter per seconde kwadraat"
acceleration.ToString("|n", CultureInfo.InvariantCulture);   // "9.81 meter per second squared"

// Dutch names with other number formatting for a single call
var dutchNames = new UnitFormatInfo(
    CultureInfo.InvariantCulture,
    DefaultUnitNameLocalizer.ForCulture(new CultureInfo("nl-NL")));
acceleration.ToString("|n", dutchNames); // "9.81 meter per seconde kwadraat"

// Use Dutch names for en-US as well
UnitFormatInfo.Register(
    new CultureInfo("en-US"),
    DefaultUnitNameLocalizer.ForCulture(new CultureInfo("nl-NL")));
```

## Custom localizers

To add or replace a language in your own application, register a localizer for a culture via `UnitFormatInfo.Register`. This takes precedence over the built-in resource files, and `UnitFormatInfo.Unregister` removes the registration.

The easiest way to add a localizer is to create a custom resource file and pass it to `DefaultUnitNameLocalizer.FromResource`. Alternatively, implement `IUnitNameLocalizer` directly or derive from `UnitNameLocalizer`.

The following example derives from `UnitNameLocalizer`. It builds names from the structure of each unit (`IUnit.NameParts`), so only declared units and prefixes need translation; prefixed and composite units are composed automatically. Everything not overridden falls back to English:

```csharp
using System.Diagnostics.CodeAnalysis;
using System.Globalization;
using Quantify.NET.Globalization;
using Quantify.NET.Quantities;
using Quantify.NET.Quantities.Units;

sealed class SpanishUnitNames : UnitNameLocalizer
{
    // Declared units are identified by a stable key: "{UnitType}.{Property}",
    // for example "LengthUnit.Meter".
    protected override bool TryGetDeclaredName(
        string key,
        [NotNullWhen(true)] out string? name)
    {
        name = key switch
        {
            "TimeUnit.Second" => "segundo",
            "TimeUnit.Hour" => "hora",
            _ => null
        };
        return name is not null;
    }

    // Grammar of composite units: the word for "per" and powers written
    // after ("squared") or before ("cubic") the unit.
    protected override string PerWord => "por";
    protected override string GetPowerSuffix(uint power) =>
        power == 2 ? "al cuadrado" : $"a la potencia {power}";
}

var acceleration = Acceleration.Of(9.81, AccelerationUnit.Meter.Per.Second.Squared);
UnitFormatInfo.Register(new CultureInfo("es"), new SpanishUnitNames());

acceleration.ToString("|n", new CultureInfo("es-ES"));
// "9,81 meter por segundo al cuadrado"
```

Override `GetPrefixName` to translate metric and binary prefixes (`kilo`, `kibi`, and so on), `GetPrefixedName` or `GetTermName` to change how prefixes and powers are combined with a unit, `GetConditionsName` to translate units at reference conditions, or `GetCompositeName` for a completely different word order. For full control, implement `IUnitNameLocalizer` directly.

`IUnit.NameParts` describes each name as:

- `SimpleUnitName`: a declared or custom unit with its stable key.
- `PrefixedUnitName`: a prefix and a unit.
- `CompositeUnitName`: units with their powers, with negative powers in the denominator.
- `ConditionsUnitName`: conditions and a unit, such as `normal` plus `cubic meter`.

In a resource file, units at reference conditions are translated with the `Conditions.normal` and `Conditions.standard` entries. `{0}` is replaced by the unit name, for example `{0} normal` (`mètre cube normal`) or `Norm{0}` (compounded to `Normkubikmeter`).

## Related pages

- [Formatting](Formatting) — the `n` unit-format flag and format providers.
- [Parsing](Parsing) — why localized display names are not guaranteed to round-trip.
- [Normal and standard volumes](../Quantities-and-Units/Normal-and-Standard-Volumes) — units at reference conditions.
