# Custom units

A unit type can register an application-specific unit with `CreateCustomUnit`. Provide an abbreviation, a display name, and the conversion factor to the quantity's base unit.

```csharp
using Quantify.NET.Quantities;
using Quantify.NET.Quantities.Units;

LengthUnit doubleUnit = LengthUnit.CreateCustomUnit(
    "du", "double unit", 2);

Length distance = Length.Of(3, doubleUnit);
Length meters = distance.ConvertTo(LengthUnit.Meter); // 6 m
```

The factor is relative to the unit type's base unit. In this example, one custom unit equals two meters.

Custom units are registered in the unit type's finite catalog and can be used in subsequent conversions and parsing. They can also be components of composite units, for example a composite abbreviation such as `du·s⁻¹` when the requested quantity supports that composition.

Unit abbreviations and names must not conflict with existing registrations. Invalid or ambiguous registrations throw `AmbiguousUnitException`; choose unique names for application-specific units.

## Aliases and explicit conversions

Use `GetAlias(abbreviation, name?)` to create or reuse an alias for a unit. An alias retains the unit's conversion behavior; when the name is omitted, it shares the source unit's name and localization.

For explicit or nonlinear conversions, `RegisterExplicitConversion(from, to, conversion)` registers a conversion using a `Func<Rational128, Rational128>`. Registrations apply to subsequent conversions for that unit type, affected conversion caches are invalidated, and duplicate registrations are rejected. This is an advanced, process-wide customization API; prefer `CreateCustomUnit` for a simple linear unit.

## Related pages

- [Unit composition and discovery](Unit-Composition) — metadata, registered units, and enumeration.
- [Parsing](../Parsing-Formatting-and-Json/Parsing) — parsing declared, prefixed, composite, and custom units.
- [Supported quantities](Supported-Quantities) — the built-in quantity catalog.
