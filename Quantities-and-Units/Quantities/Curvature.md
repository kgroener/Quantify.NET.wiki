# Curvature

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Curvature is a measure of how quickly a curve changes direction at a given point.

**SI unit:** `m^-1`

### Practical use

Use `Curvature` for how quickly a curve changes direction and geometric calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Curvature * Length` | `Angle` |
| `Length * Curvature` | `Angle` |
| `Angle / Curvature` | `Length` |

### Defined units

**Unit type:** `CurvatureUnit`

**Base unit:** `BaseUnit` (`m⁻¹`; per meter)

**SI base unit:** `SIBaseUnit` (`m⁻¹`; per meter)

Composite factories: `CreateFrom(LengthUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
