# Pressure references

Pressures are often measured relative to a reference. `Pressure<TValue, TReference>` stores the reference in the type, so pressures with different references cannot be mixed by accident:

| Reference | Postfix | Referenced to |
| --- | --- | --- |
| `Absolute` | `(a)` | A perfect vacuum (0 Pa) |
| `Gauge` | `(g)` | Standard atmospheric pressure (1 atm = 101325 Pa) |
| `Differential` | `(d)` | Another, unknown pressure (a pressure difference) |

Referenced units are created from any `PressureUnit` with the `Absolute()`, `Gauge()`, `Differential()` or `ReferencedTo<TReference>()` extension methods:

```csharp
using Quantify.NET.Quantities;
using Quantify.NET.Quantities.Units;

PressureUnit<Gauge> barGauge = PressureUnit.Bar.Gauge();           // "bar (g)"
PressureUnit<Absolute> pascalAbsolute = PressureUnit.Pascal.Absolute(); // "Pa (a)"
PressureUnit<Differential> barDifferential = PressureUnit.Bar.ReferencedTo<Differential>(); // "bar (d)"
PressureUnit unreferenced = barGauge.BaseForm;                     // PressureUnit.Bar

var tyre = Pressure<double, Gauge>.Of(2.2, PressureUnit.Bar.Gauge());

// Unit conversions keep the reference
Pressure<double, Gauge> tyreInPascal = tyre.ConvertTo(PressureUnit.Pascal.Gauge()); // 220000 Pa (g)

// Differential pressures are the delta type: they can be added to or subtracted from any referenced pressure.
// The result keeps the unit and reference of the left operand.
var drop = Pressure<double, Differential>.Of(30000, PressureUnit.Pascal.Differential());
Pressure<double, Gauge> afterLeak = tyre - drop;                   // 1.9 bar (g)

// Casting to an unreferenced Pressure<TValue> ignores the reference pressure; the value is reinterpreted.
var atm = Pressure<double, Gauge>.Of(0, PressureUnit.Bar.Gauge());
Pressure<double> unreferencedPressure = (Pressure<double>)atm;      // 0 bar
```

To convert between references, use the `ConvertTo<TReferenceTo>` method of `Pressure<TValue, TReference>`:

```csharp
var absoluteTyre = tyre.ConvertTo<Absolute>();   // 3.21325 bar (a)
var gaugeTyre = absoluteTyre.ConvertTo<Gauge>(); // 2.2 bar (g)
```

A differential pressure has no known reference, so converting it to or from `Absolute` or `Gauge` throws an `InvalidOperationException`.

## Custom references

Implement `IPressureOffset<TSelf>` to define a custom pressure reference. The interface supplies the unit `PostFix` and a `Reference` property of type `Pressure<Rational128>`, and provides default conversion behavior that can be customized when the reference requires it. The built-in `Absolute`, `Gauge`, and `Differential` types illustrate the pattern.

## Related pages

- [Quantities and units](../Quantities-and-Units) — general quantity and unit conversion.
- [Arithmetic operations](../Arithmetic-Operations) — arithmetic with referenced and difference quantities.
- [Normal and standard volumes](Normal-and-Standard-Volumes) — another kind of quantity with reference conditions encoded in its unit type.
