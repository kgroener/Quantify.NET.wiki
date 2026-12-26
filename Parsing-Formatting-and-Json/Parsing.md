# Parsing

Use `Parse` to read a quantity or a unit, or `TryParse` when the input may be invalid:

```csharp
using Quantify.NET.Quantities;
using Quantify.NET.Quantities.Units;

Length distance = Length.Parse("5 m");
LengthUnit centimeters = LengthUnit.Parse("cm");
PowerUnit power = PowerUnit.Parse("kg·m²·s⁻³");
LengthUnit namedUnit = LengthUnit.Parse("kilometer");
```

Parsing supports abbreviations, declared English unit names, metric-prefixed variants, and registered custom units. Custom units can also be components of composite units, such as `myunit·s⁻¹`.

Composite abbreviations may use separators such as a middle dot (`·`), period (`.`), asterisk (`*`), or multiplication sign (`×`). Powers can be written with superscripts or `^` notation. Parenthesized denominators and the supported solidus notations are also accepted; use [Parsing options](Parsing-Options) to restrict them.

Names are case-sensitive and use the supplied culture, or the current culture when none is supplied. Declared units and their metric-prefixed variants take precedence over custom units. A custom abbreviation takes precedence over a custom name; if custom names match each other, the unit with the first abbreviation in ordinal order is selected.

Plurals, spelling variants, localized names, and general composite-name phrases are not guaranteed to parse. The `n` format is intended for display and does not guarantee a parse round trip. Use abbreviations for reliable interchange.

String and span-based parsing APIs are available. Parsing can also resolve input that matches more than one quantity or unit through an `AmbiguousUnitResolver`; see [Parsing options and ambiguous units](Parsing-Options).

## Related pages

- [Parsing options](Parsing-Options) — notation, ASCII substitution, and ambiguity resolution.
- [Formatting](Formatting) — produce parseable abbreviation formats and display-oriented names.
- [Custom units](../Quantities-and-Units/Custom-Units) — register units for parsing and conversion.
- [JSON serialization](Json-Serialization) — JSON uses the same unit parsing rules when reading values.
