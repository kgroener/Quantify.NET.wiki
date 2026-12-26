# Parsing options and ambiguous units

The `Parse` and `TryParse` overloads of units (for example `LengthUnit.Parse`) and quantities (`Quantity.Parse`) accept an optional `ParsingOptions` in the `Quantify.NET.Parsing` namespace. When no options are supplied, `ParsingOptions.Default` is used.

Options are immutable records. Use a `with` expression to derive new options. The older `TryParse` overloads with a `throwWhenAmbiguous` Boolean are obsolete; use `ParsingOptions.Strict` or `ParsingOptions.FirstMatch` instead.

```csharp
using Quantify.NET.Parsing;
using Quantify.NET.Quantities.Base;
using Quantify.NET.Quantities.Units;

// Only accept abbreviations, plain Unicode notation and parenthesized denominators
var options = ParsingOptions.Default with
{
    Mode = ParsingOptions.ParseMode.ByAbbreviation,
    AllowAsciiSubstitution = false,
    AcceptedDenominators = ParsingOptions.DenominatorNotations.Canonical
        | ParsingOptions.DenominatorNotations.GroupedDenominator,
};

ThermalConductivityUnit.TryParse("W/(m·K)", null, options, out var unit); // true
ThermalConductivityUnit.TryParse("W/m/K", null, options, out _);          // false
LengthUnit.TryParse("kilometer", null, options, out _);                   // false
```

## Options

| Option | Description | Default |
| --- | --- | --- |
| `Mode` | Parse units `ByAbbreviation` (for example `km`), `ByName` (for example `kilometer`), or `ByAbbreviationOrName`. Composite units are parsed by abbreviation only. | `ByAbbreviationOrName` |
| `AllowAsciiSubstitution` | Accept ASCII substitutes for Unicode characters: `.` and `*` as separators, exponents such as `m2`, `m^2`, or `s-1`, `u` for the micro prefix (`um`), and the ASCII postfix of [normal and standard volumes](../Quantities-and-Units/Normal-and-Standard-Volumes) (for example `m3n`). | `true` |
| `AcceptedDenominators` | The accepted notations for the denominator of a composite unit. This is a flags enumeration; see below. | `All` |
| `AmbiguousUnitResolver` | Selects the unit when the input matches several units. | `PreferMetric` |

## Denominator notations

The `DenominatorNotations` flags can be combined:

| Flag | Description | Example |
| --- | --- | --- |
| `Canonical` | Reciprocal exponents | `W·m⁻¹·K⁻¹` |
| `Solidus` | Read from left to right; each solidus divides by the next term only | `W/m/K` |
| `GroupedDenominator` | The denominator is enclosed in parentheses | `W/(m·K)` |
| `UngroupedDenominator` | All terms after the solidus form the denominator, as common in engineering | `W/m·K` |
| `All` | All of the above | |

Units without a denominator, such as `m` or `kW·h`, are accepted in every notation. A single-term denominator, such as `m/s²`, is accepted by each of the solidus notations (`Solidus`, `GroupedDenominator`, and `UngroupedDenominator`).

## Ambiguous units

A unit can be ambiguous: it can belong to several quantities, such as `cs` for both `Time` and `HalfLife`, or a composite unit can have several readings, such as `m` for meter or minute and `h` for hour or hand in `kcal/(m·h·°C)`.

The `AmbiguousUnitResolver` picks one of the candidates. Candidates are offered in order of preference, starting with the least complex quantity and the reading with the fewest non-metric units. The predefined resolvers and matching preset options are:

| Resolver | Preset options | Behavior |
| --- | --- | --- |
| `AmbiguousUnitResolver.PreferMetric` | `ParsingOptions.Default`, `ParsingOptions.PreferMetric` | Selects the candidate with the fewest non-metric units; when several are equally metric, the first is selected |
| `AmbiguousUnitResolver.FirstMatch` | `ParsingOptions.FirstMatch` | Selects the first candidate |
| `AmbiguousUnitResolver.Strict` | `ParsingOptions.Strict` | Throws `AmbiguousUnitException`; the strict preset also only parses abbreviations and disables ASCII substitution |

For example, strict parsing rejects an ambiguous quantity instead of silently choosing one:

```csharp
ThermalConductivityUnit.Parse("kcal/(m·h·°C)", null, ParsingOptions.Strict);
Quantity.Parse("5 cs", null, ParsingOptions.Strict);
```

## Custom resolvers

To create a custom resolver, derive from `AmbiguousUnitResolver` and override `GetPreferredUnit`. It is called for each candidate `b`, with the currently preferred unit `a` (`null` for the first candidate). Return `Preference.For(unit)` to keep a preference and continue, `Preference.StopWith(unit)` to select a unit immediately, or `Preference.None` to reject the ambiguity and throw `AmbiguousUnitException`:

```csharp
using Quantify.NET.Parsing;
using Quantify.NET.Quantities.Base;
using Quantify.NET.Quantities.Units;
using Quantify.NET.Quantities.Units.Base.Contracts;

sealed class PreferHalfLifeResolver : AmbiguousUnitResolver
{
    public override Preference GetPreferredUnit(string s, IUnit? a, IUnit b) =>
        b is HalfLifeUnit ? Preference.StopWith(b) : Preference.For(a ?? b);
}

var options = ParsingOptions.Default with
{
    AmbiguousUnitResolver = new PreferHalfLifeResolver()
};
var quantity = Quantity.Parse("5 cs", null, options); // HalfLife
```

## Related pages

- [Parsing](Parsing) — the basic parsing syntax and accepted names.
- [Formatting](Formatting) — output formats that can be parsed back when using abbreviations.
- [Normal and standard volumes](../Quantities-and-Units/Normal-and-Standard-Volumes) — ASCII postfixes for conditioned volumes.
