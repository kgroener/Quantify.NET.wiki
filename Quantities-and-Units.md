# Quantities and units

Quantify.NET represents each physical quantity as a distinct type. Units belong to their quantity type (`LengthUnit`, `MassUnit`, and so on), which prevents accidentally assigning a unit from a different dimension.

The library offers non-generic quantities such as `Length` and generic forms such as `Length<TValue>`. Generic quantities let an application select its numeric representation.

## Convert units

Use `ConvertTo` to express a quantity in another unit of the same quantity:

```csharp
using Quantify.NET.Quantities;
using Quantify.NET.Quantities.Units;

Length meters = Length.Of(5, LengthUnit.Meter);
Length feet = meters.ConvertTo(LengthUnit.Foot);
```

## Documentation

- [Supported quantities](Supported-Quantities) — the complete catalog, SI units, descriptions, and links to per-quantity detail pages.
- [Unit composition and discovery](Unit-Composition) — complex units, fluent unit builders, metadata, composite components, and lazy enumeration.
- [Numeric types](Numeric-Types) — floating-point and rational backing types for generic quantities.
- [Custom units](Custom-Units) — register a unit with a name, abbreviation, and conversion factor.

## Special quantity types

Some quantities need additional type information to avoid ambiguous calculations:

- [Pressure](Pressure) and [pressure references](Pressure-References) — `Pressure<TValue, TReference>` distinguishes absolute, gauge, and differential pressures.
- [Volume](Volume), [VolumeFlow](VolumeFlow), and [normal and standard volumes](Normal-and-Standard-Volumes) — conditioned forms preserve reference conditions in the unit type.
- [Ratio](Ratio) and [Ratios](Ratios) — `Ratio` is a dimensionless quantity for percentages, parts-per notation, and scaling other quantities.

## Fluent builders

The [getting started guide](Getting-Started) shows how to construct quantities directly from numeric literals. The [unit composition page](Unit-Composition) explains the available unit-builder chains and their limitations.
