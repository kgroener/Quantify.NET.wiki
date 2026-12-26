# Normal and standard volumes

The volume of a gas depends on its temperature and pressure, so gas volumes and flows are often specified at reference conditions. `NormalVolume` and `StandardVolume` (and the corresponding `NormalVolumeFlow` and `StandardVolumeFlow`) store these conditions in their unit type, `VolumeUnit<TConditions>` and `VolumeFlowUnit<TConditions>`, so they cannot be mixed with each other or with an actual `Volume` by accident:

| Conditions | Postfix | ASCII postfix | Temperature | Pressure |
| --- | --- | --- | --- | --- |
| `NormalConditions` | `ₙ` (subscript n) | `n` | 0 °C | 1 atm (101325 Pa) |
| `StandardConditions` | `ₛ` (subscript s) | `s` | 20 °C | 1 atm (101325 Pa) |

Units at conditions are created from any `VolumeUnit` or `VolumeFlowUnit` with the `Normal()`, `Standard()` or `AtConditions<TConditions>()` extension methods:

```csharp
using Quantify.NET.Quantities;
using Quantify.NET.Quantities.Units;

VolumeUnit<NormalConditions> normalCubicMeter = VolumeUnit.SIBaseUnit.Normal();      // "m³ₙ"
VolumeUnit<StandardConditions> standardLiter = VolumeUnit.Liter.Standard();          // "lₛ"
VolumeFlowUnit<NormalConditions> normalCubicMeterPerHour = VolumeFlowUnit.CreateFrom(LengthUnit.Meter, TimeUnit.Hour).Normal(); // "m³ₙ·h⁻¹"
VolumeUnit actual = standardLiter.BaseForm;                                          // VolumeUnit.Liter

var gas = NormalVolume.Parse("1200 m³ₙ");

NormalVolumeFlow flow = gas / Time.Of(4, TimeUnit.Hour);                            // 300 m³ₙ·h⁻¹
NormalVolume perDay = flow * Time.Of(1, TimeUnit.Day);                              // 7200 m³ₙ
Time duration = gas / flow;                                                         // 14400 s

// Converting between normal and standard conditions applies the ideal gas law: V₂ = V₁ · (p₁ / p₂) · (T₂ / T₁)
StandardVolume standard = (StandardVolume)gas;                                      // ≈ 1287.86 m³ₛ
StandardVolumeFlow standardFlow = (StandardVolumeFlow)flow;                         // ≈ 321.97 m³ₛ·h⁻¹
```

The gas flow units of mass flow controllers are available in `NormalVolumeFlowUnits`. Although their names say "standard", they are specified at normal conditions (0 °C and 1 atm), so they are units of `NormalVolumeFlow`:

| Unit | Abbreviation | Equal to |
| --- | --- | --- |
| `NormalVolumeFlowUnits.SCCM` | `sccm` | `ccₙ·m⁻¹` |
| `NormalVolumeFlowUnits.SLPM` | `slpm` | `lₙ·m⁻¹` |
| `NormalVolumeFlowUnits.SLM` | `slm` | `lₙ·m⁻¹` (alias of `slpm`) |

In these expressions, `m` is the library's abbreviation for `TimeUnit.Minute`, not `LengthUnit.Meter`.

```csharp
NormalVolumeFlow flow = NormalVolumeFlow.Parse("500 sccm");                         // 500 sccm
NormalVolumeFlow slpm = flow.ConvertTo(NormalVolumeFlowUnits.SLPM);                  // 0.5 slpm
NormalVolume volume = flow * Time.Of(1, TimeUnit.Hour);                             // 30000 ccₙ
```

The plain ASCII postfix can be used instead of the subscript: the units parse from e.g. `m^3n`, `m^3n/h` or `m³s/h`, and the ASCII format (`a`) writes it, e.g. `m^3n.h^-1` (or `m^3n/h` with `af`).

## Custom conditions

Implement `IUnitConditions<TSelf>` to define a custom condition set with temperature, pressure, Unicode and ASCII postfixes, and a name prefix. `AtConditions<TConditions>()` creates units for that condition type. For volume flows, `Quantify.NET.Extensions.QuantityExtensions.ToConditions` converts between condition sets using the ideal gas law and supports the library's numeric types.

## Related pages

- [Pressure references](Pressure-References) — reference information in pressure quantity and unit types.
- [Parsing](../Parsing-Formatting-and-Json/Parsing) — parsing conditioned volume units and their ASCII forms.
- [Formatting](../Parsing-Formatting-and-Json/Formatting) — formatting ASCII and localized unit names.
