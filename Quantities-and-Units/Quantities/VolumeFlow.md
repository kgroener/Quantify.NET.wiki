# VolumeFlow

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Base form

Volume flow is the movement of a volume per unit of time.

**SI unit:** `m³·s⁻¹`

### Practical use

Use `VolumeFlow` for volumetric flow rates and fluid-transfer calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Density * VolumeFlow` | `MassFlow` |
| `Pressure * VolumeFlow` | `Power` |
| `Time * VolumeFlow` | `Volume` |
| `VolumeFlow * Density` | `MassFlow` |
| `VolumeFlow * Pressure` | `Power` |
| `VolumeFlow * Time` | `Volume` |
| `Volume / VolumeFlow` | `Time` |
| `VolumeFlow / Area` | `Velocity` |

### Defined units

**Unit type:** `VolumeFlowUnit`

**Base unit:** `BaseUnit` (`l·s⁻¹`; liter per second)

**SI base unit:** `SIBaseUnit` (`m³·s⁻¹`; cubic meter per second)

Composite factories: `CreateFrom(VolumeUnit, TimeUnit)`, `CreateFrom(LengthUnit, TimeUnit)`.

No additional separately named units are declared on the base unit type. Use the composite factories and the named normal-condition flow units below.

For each base `VolumeFlowUnit`, `Normal()` and `Standard()` create conditioned variants. Named normal-condition flow units are:

| Unit | Abbreviation | Notes |
| --- | --- | --- |
| `NormalVolumeFlowUnits.SCCM` | `sccm` | normal conditions |
| `NormalVolumeFlowUnits.SLPM` | `slpm` | normal conditions |
| `NormalVolumeFlowUnits.SLM` | `slm` | alias of SLPM |

### Non-standard behavior and API

Conditioned flow units are created with `Normal()`, `Standard()`, or `AtConditions<TConditions>()`. `Quantify.NET.Extensions.QuantityExtensions.ToConditions` converts a flow between condition sets using the ideal gas law. Named `NormalVolumeFlowUnits` include SCCM, SLPM, and the SLM alias. See [Normal and standard volumes](../Normal-and-Standard-Volumes).

## Normal volume flow

Normal volume flow is the movement of a normal volume per unit of time, see normal and standard volumes.

**SI unit:** `m³ₙ·s⁻¹`

### Practical use

Use `NormalVolumeFlow` for gas flow rates specified at normal conditions.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `NormalVolumeFlow * Time` | `NormalVolume` |
| `Time * NormalVolumeFlow` | `NormalVolume` |
| `NormalVolume / NormalVolumeFlow` | `Time` |

### Defined units

**Unit type:** `VolumeFlowUnit<NormalConditions>`

**Base form base unit:** `BaseUnit` (`l·s⁻¹`; liter per second)

**Base form SI base unit:** `SIBaseUnit` (`m³·s⁻¹`; cubic meter per second)

Composite factories: `CreateFrom(VolumeUnit, TimeUnit)`, `CreateFrom(LengthUnit, TimeUnit)`.

No additional separately named units are declared on the base unit type. Use the composite factories and the named normal-condition flow units below.

For each base `VolumeFlowUnit`, `Normal()` and `Standard()` create conditioned variants. Named normal-condition flow units are:

| Unit | Abbreviation | Notes |
| --- | --- | --- |
| `NormalVolumeFlowUnits.SCCM` | `sccm` | normal conditions |
| `NormalVolumeFlowUnits.SLPM` | `slpm` | normal conditions |
| `NormalVolumeFlowUnits.SLM` | `slm` | alias of SLPM |

### Non-standard behavior and API

Uses `VolumeFlowUnit<NormalConditions>`. SCCM, SLPM, and SLM are named normal-condition flow units despite their “standard” names.

## Standard volume flow

Standard volume flow is the movement of a standard volume per unit of time, see normal and standard volumes.

**SI unit:** `m³ₛ·s⁻¹`

### Practical use

Use `StandardVolumeFlow` for gas flow rates specified at standard conditions.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `StandardVolumeFlow * Time` | `StandardVolume` |
| `Time * StandardVolumeFlow` | `StandardVolume` |
| `StandardVolume / StandardVolumeFlow` | `Time` |

### Defined units

**Unit type:** `VolumeFlowUnit<StandardConditions>`

**Base form base unit:** `BaseUnit` (`l·s⁻¹`; liter per second)

**Base form SI base unit:** `SIBaseUnit` (`m³·s⁻¹`; cubic meter per second)

Composite factories: `CreateFrom(VolumeUnit, TimeUnit)`, `CreateFrom(LengthUnit, TimeUnit)`.

No additional separately named units are declared on the base unit type. Use the composite factories and the named normal-condition flow units below.

For each base `VolumeFlowUnit`, `Normal()` and `Standard()` create conditioned variants. Named normal-condition flow units are:

| Unit | Abbreviation | Notes |
| --- | --- | --- |
| `NormalVolumeFlowUnits.SCCM` | `sccm` | normal conditions |
| `NormalVolumeFlowUnits.SLPM` | `slpm` | normal conditions |
| `NormalVolumeFlowUnits.SLM` | `slm` | alias of SLPM |

### Non-standard behavior and API

Uses `VolumeFlowUnit<StandardConditions>`. Convert between normal and standard flow with the ideal gas law or `ToConditions`.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
