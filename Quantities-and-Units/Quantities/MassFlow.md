# MassFlow

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

MassFlow is a measure of the mass of a substance passing per unit of time.

**SI unit:** `kg.s^-1`

### Practical use

Use `MassFlow` for mass transfer rates and process engineering.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `MassFlow * Time` | `Mass` |
| `MassFlow * Velocity` | `Force` |
| `Time * MassFlow` | `Mass` |
| `Velocity * MassFlow` | `Force` |
| `Mass / MassFlow` | `Time` |
| `MassFlow / Density` | `VolumeFlow` |

### Defined units

**Unit type:** `MassFlowUnit`

**Base unit:** `BaseUnit` (`kg·s⁻¹`; kilogram per second)

**SI base unit:** `SIBaseUnit` (`kg·s⁻¹`; kilogram per second)

Composite factories: `CreateFrom(MassUnit, TimeUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
