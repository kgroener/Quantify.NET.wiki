# Pressure

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Base form

Pressure is the force applied perpendicular to the surface of an object per unit area over which that force is distributed. Absolute, gauge and differential pressures are supported through Pressure<TValue, TReference>, see pressure references.

**SI unit:** `Pa`

### Practical use

Use `Pressure` for absolute, gauge, differential, and general pressure measurements.

### Arithmetic

The unreferenced `Pressure` type supports the common generated operations and ratio scaling. Referenced forms have separate delta and conversion rules in the section below. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Area * Pressure` | `Force` |
| `Compressibility * Pressure` | `double` |
| `Pressure * Area` | `Force` |
| `Pressure * Compressibility` | `double` |
| `Pressure * Time` | `DynamicViscosity` |
| `Pressure * Volume` | `Energy` |
| `Pressure * VolumeFlow` | `Power` |
| `Time * Pressure` | `DynamicViscosity` |
| `Volume * Pressure` | `Energy` |
| `VolumeFlow * Pressure` | `Power` |
| `DynamicViscosity / Pressure` | `Time` |
| `Force / Pressure` | `Area` |
| `Pressure / Area` | `Force` |
| `Pressure / Length` | `PressureGradient` |
| `Pressure / PressureGradient` | `Length` |

### Defined units

**Unit type:** `PressureUnit`

**Base unit:** `BaseUnit` (`Pa`; pascal)

**SI base unit:** `SIBaseUnit` (`kg·m⁻¹·s⁻²`; kilogram per meter second squared)

Composite factories: `CreateFrom(ForceUnit, AreaUnit)`, `CreateFrom(ForceUnit, LengthUnit)`, `CreateFrom(MassUnit, LengthUnit, TimeUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Atmosphere` | `atm` | atmosphere | no |  |
| `Bar` | `bar` | bar | yes |  |
| `FootMercury` | `'Hg` | foot of mercury | no | alias |
| `FootMercury` | `ftHg` | foot of mercury | no |  |
| `FootWater` | `'H₂O` | foot of water | no | alias |
| `FootWater` | `ftH2O` | foot of water | no | alias |
| `FootWater` | `ftH₂O` | foot of water | no |  |
| `InchMercury` | `"Hg` | inch of mercury | no | alias |
| `InchMercury` | `inHg` | inch of mercury | no |  |
| `InchWater` | `"H₂O` | inch of water | no | alias |
| `InchWater` | `inH2O` | inch of water | no | alias |
| `InchWater` | `inH₂O` | inch of water | no |  |
| `MeterMercury` | `mHg` | meter of mercury | yes |  |
| `MeterWater` | `mH2O` | meter of water | yes | alias |
| `MeterWater` | `mH₂O` | meter of water | yes |  |
| `PSI` | `psi` | pound-force per square inch | no |  |
| `Pascal` | `Pa` | pascal | yes |  |
| `Torr` | `torr` | torr | no |  |

### Non-standard behavior and API

Referenced pressures use `Pressure<TValue, TReference>` with `Absolute`, `Gauge`, or `Differential` references. Use `ConvertTo<TReferenceTo>()` to change references. Differential pressures have no known reference, so conversions to or from absolute/gauge references throw `InvalidOperationException`. Casting to unreferenced `Pressure<TValue>` reinterprets the value rather than converting the reference. See [Pressure references](../Pressure-References).

## Referenced pressures

Referenced pressure stores its reference in the generic type, preventing absolute, gauge, and differential pressures from being mixed accidentally.

**SI unit:** `Pa`

### Practical use

Use `Pressure<TValue,TReference>` for absolute, gauge, and differential pressure measurements with explicit references.

### Arithmetic

Referenced pressures support addition and subtraction of `Pressure<TValue, Differential>`; the result keeps the left operand’s reference and unit. Division of two referenced pressures produces a ratio. Scalar operations follow the common generated API.
Referenced forms do not support ratio scaling. Use the differential form for pressure deltas.

| Operation | Result |
| --- | --- |
| `Pressure<TValue,TReference> + Pressure<TValue,Differential>` | `Pressure<TValue,TReference>` |
| `Pressure<TValue,TReference> - Pressure<TValue,Differential>` | `Pressure<TValue,TReference>` |
| `Pressure<TValue,TReference> / Pressure<TValue,TReference>` | `Ratio<TValue>` |

### Defined units

**Unit type:** `PressureUnit<TReference>`

**Base form base unit:** `BaseUnit` (`Pa`; pascal)

**Base form SI base unit:** `SIBaseUnit` (`kg·m⁻¹·s⁻²`; kilogram per meter second squared)

Composite factories: `CreateFrom(ForceUnit, AreaUnit)`, `CreateFrom(ForceUnit, LengthUnit)`, `CreateFrom(MassUnit, LengthUnit, TimeUnit)`.

The declared units are the same base units listed on the base-form section; conditioned or referenced forms add their postfix/reference metadata.

The reference is part of the unit and quantity type:

| Reference | Postfix | Referenced to |
| --- | --- | --- |
| `Absolute` | `(a)` | A perfect vacuum (0 Pa) |
| `Gauge` | `(g)` | Standard atmospheric pressure (1 atm = 101325 Pa) |
| `Differential` | `(d)` | Another, unknown pressure (a pressure difference) |

### Non-standard behavior and API

Referenced pressures use `Pressure<TValue, TReference>` with `Absolute`, `Gauge`, or `Differential` references. Use `ConvertTo<TReferenceTo>()` to change references. Differential pressures have no known reference, so conversions to or from absolute/gauge references throw `InvalidOperationException`. Casting to unreferenced `Pressure<TValue>` reinterprets the value rather than converting the reference. See [Pressure references](../Pressure-References).

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
