# HeatCapacity

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Heat capacity is the amount of heat energy required to raise the temperature of a substance by a certain amount.

**SI unit:** `J.K^-1`

### Practical use

Use `HeatCapacity` for thermal energy storage and temperature-change calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `HeatCapacity * TemperatureDifference` | `Heat` |
| `TemperatureDifference * HeatCapacity` | `Heat` |
| `Heat / HeatCapacity` | `TemperatureDifference` |
| `HeatCapacity / Mass` | `SpecificHeatCapacity` |
| `HeatCapacity / SpecificHeatCapacity` | `Mass` |

### Defined units

**Unit type:** `HeatCapacityUnit`

**Base unit:** `BaseUnit` (`J·K⁻¹`; joule per Kelvin)

**SI base unit:** `SIBaseUnit` (`kg·m²·s⁻²·K⁻¹`; kilogram meter squared per second squared Kelvin)

Composite factories: `CreateFrom(HeatUnit, TemperatureDifferenceUnit)`, `CreateFrom(MassUnit, LengthUnit, TimeUnit, TemperatureDifferenceUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
