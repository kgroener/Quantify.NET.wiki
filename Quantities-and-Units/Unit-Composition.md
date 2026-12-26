# Unit composition and discovery

Unit builders create prefixed and composite units. For example, power can be expressed using its base dimensions:

```csharp
using Quantify.NET.Quantities;
using Quantify.NET.Quantities.Units;

Power watts = Power.Of(5, PowerUnit.Kilo.Gram.Meter.Squared.Per.Second.Cubed);
Power logarithmic = watts.ConvertTo(PowerUnit.DecibelMilliwatt);
```

The fluent quantity builders provide the same composition style starting from a numeric literal. Import `Quantify.NET.Extensions.Builders`:

```csharp
using Quantify.NET.Extensions.Builders;
using Quantify.NET.Quantities;

Length<double> distance = 100d.Kilo.Meter;
Area<double> area = 100d.Meter.Squared;
Volume<double> volume = 100d.Meter.Cubed;
Velocity<double> velocity = 100d.Meter.Per.Second;
Acceleration<double> acceleration = 100d.Meter.Per.Second.Squared;
Power<double> power = 100d.Gram.Meter.Squared.Per.Second.Cubed;
Impulse<double> impulse = 100d.Kip.Second;
Torque<double> torque = 100d.Kilo.Newton.Meter;
Velocity<double> speed = 100d.Foot.Per.Minute;
```

Chains spanning more than two dimensions, such as `Gram.Meter.Per.Second`, are only available in the unit's SI base unit and base unit form. Any other combination can be built through the unit builders, for example `Impulse.Of(100, ImpulseUnit.Pound.Foot.Per.Hour)`.

## Unit metadata

Every unit exposes runtime metadata for its quantity type, including its unit type, dimensions, base units, and an immutable catalog of registered units:

```csharp
using System.Collections.Generic;
using Quantify.NET.Quantities.Units;
using Quantify.NET.Quantities.Units.Base.Contracts;

FrequencyUnit siBaseUnit = FrequencyUnit.SIBaseUnit; // FrequencyUnit.Per.Second
FrequencyUnit baseUnit = FrequencyUnit.BaseUnit;     // FrequencyUnit.Hertz
Dimensions dimensions = FrequencyUnit.Dimensions;    // time⁻¹
IReadOnlyList<FrequencyUnit> frequencyUnits = FrequencyUnit.RegisteredUnits;

IUnitMetadata metadata = FrequencyUnit.RevolutionsPerMinute.Metadata;

metadata.UnitType;    // typeof(FrequencyUnit)
metadata.SIBaseUnit;  // FrequencyUnit.Per.Second
metadata.BaseUnit;    // FrequencyUnit.Hertz
metadata.Dimensions;  // time⁻¹
metadata.Units;       // immutable IReadOnlyList<IUnit>
```

`RegisteredUnits` is the finite, immutable registered catalog. It is not the lazy sequence of every possible prefixed or composite variant. The older `Units` property is obsolete; use `RegisteredUnits` instead.

`BaseUnit` is the library's default base unit, while `SIBaseUnit` is the SI base composition. They can differ: for example, `PowerUnit.BaseUnit` is `Joule.Per.Second`, whereas `PowerUnit.SIBaseUnit` is the kilogram/metre/second composition. Use `ConvertToBaseUnit()` or `ConvertToSIUnit()` when you need one of those specific representations.

## Prefixes and aliases

Metric prefixes are available through the unit builders and are described by `MetricUnitPrefix`. `InformationUnit` also provides binary-prefix builders, such as `InformationUnit.Kibi.Byte` (`KiB`) and `InformationUnit.Mebi.Byte` (`MiB`). Unit aliases can be created with `GetAlias`; see [Custom units](Custom-Units) for aliases and explicit conversion registration.

## Composite components

Composite units can be inspected without knowing their arity. Components are flattened to the units used by the canonical composition:

```csharp
using Quantify.NET.Quantities.Units;
using Quantify.NET.Quantities.Units.Base.Contracts;

ForceUnit forceUnit = ForceUnit.Kilo.Gram.Meter.Per.Second.Squared;

forceUnit.IsComposite; // true
forceUnit.Components;  // kg, m, s
forceUnit.TryGetComponents(out IReadOnlyList<IUnit>? components);
```

The arity-specific `ICompositeUnit<...>.CreateFrom` factories are public static abstract members in `Quantify.NET.Quantities.Units.Base.Composition.Contracts`, so generic algorithms can create composite units while retaining compile-time component types.

## Enumerate quantities and units

`QuantityList.GetQuantities()` returns all quantity types known to the library. Each quantity descriptor exposes its name, a create method, and unit enumeration.

`EnumerateUnits()` is available on unit types, quantity types, and runtime quantity descriptors:

```csharp
using System.Collections.Generic;
using System.Linq;
using Quantify.NET.Quantities;
using Quantify.NET.Quantities.Units;
using Quantify.NET.Quantities.Units.Base.Contracts;

// Strongly typed, via the unit type
IEnumerable<AreaUnit> areaUnits = AreaUnit.EnumerateUnits();

// Weakly typed, via the quantity type
IEnumerable<IUnit> lengthUnits = Length.EnumerateUnits();

// At runtime, without knowing the quantity type at compile time
foreach (QuantityList.Quantity quantity in QuantityList.GetQuantities())
{
    IEnumerable<IUnit> units = quantity.EnumerateUnits().Take(100);
    IQuantity<double> q = quantity.Create<double>(1, units.First());
}
```

Units are yielded from least to most complex:

1. Declared units and registered custom units.
2. Metric-prefixed variants of units that allow metric prefixes, ordered by prefix power.
3. Composite units, ordered by their number of components and built recursively from component units.

Because composite units are combined recursively, the sequence can be very large. It is generated lazily, so always limit it with `Take`, `First`, or `Where` instead of materializing it with `ToList()`. Use `RegisteredUnits` when only the finite registered catalog is needed.

## Related pages

- [Custom units](Custom-Units) — add application-specific units to the registered catalog.
- [Supported quantities](Supported-Quantities) — the quantity catalog.
- [Parsing](../Parsing-Formatting-and-Json/Parsing) — parse simple and composite unit abbreviations.
