# Intensity

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

In physics and many other areas of science and engineering the intensity or flux of radiant energy is the power transferred per unit area, where the area is measured on the plane perpendicular to the direction of propagation of the energy.

**SI unit:** `W.m^-2`

### Practical use

Use `Intensity` for radiant power transferred per unit area.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Area * Intensity` | `Power` |
| `Intensity * Area` | `Power` |
| `Power / Intensity` | `Area` |

### Defined units

**Unit type:** `IntensityUnit`

**Base unit:** `BaseUnit` (`W·m⁻²`; watt per meter squared)

**SI base unit:** `SIBaseUnit` (`kg·s⁻³`; kilogram per second cubed)

Composite factories: `CreateFrom(PowerUnit, LengthUnit)`, `CreateFrom(PowerUnit, AreaUnit)`, `CreateFrom(MassUnit, TimeUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
