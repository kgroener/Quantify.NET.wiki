# Pressure references

Pressure values can be referenced to different baselines. Quantify.NET models the reference in the type parameter of `Pressure<TValue, TReference>`, helping prevent accidental mixing of absolute, gauge, and differential values.

| Reference | Unit postfix | Reference point |
| --- | --- | --- |
| `Absolute` | `(a)` | Perfect vacuum (0 Pa) |
| `Gauge` | `(g)` | Standard atmospheric pressure (101325 Pa) |
| `Differential` | `(d)` | A pressure difference with no known absolute reference |

Create referenced units with `Absolute()`, `Gauge()`, `Differential()`, or `ReferencedTo<TReference>()`:

```csharp
using Quantify.NET.Quantities;
using Quantify.NET.Quantities.Units;

var tyre = Pressure<double, Gauge>.Of(2.2, PressureUnit.Bar.Gauge());
Pressure<double, Gauge> inPascals = tyre.ConvertTo(PressureUnit.Pascal.Gauge());
```

Conversions between reference types use `ConvertTo<TReferenceTo>()`:

```csharp
var absolute = tyre.ConvertTo<Absolute>();
var gauge = absolute.ConvertTo<Gauge>();
```

Differential pressure represents a delta and can be added to or subtracted from a referenced pressure; the result retains the reference and unit of the left operand. A differential pressure cannot be converted to or from absolute or gauge pressure because its reference is unknown; such a conversion throws `InvalidOperationException`.

Casting a referenced pressure to the unreferenced `Pressure<TValue>` discards the reference and reinterprets the value; it does not apply an atmospheric-pressure offset.