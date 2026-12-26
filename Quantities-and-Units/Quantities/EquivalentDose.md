# EquivalentDose

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Equivalent dose is a measure of the biological effect of ionizing radiation.

**SI unit:** `Sv`

### Practical use

Use `EquivalentDose` for biological radiation dose and radiological protection.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `EquivalentDose * Mass` | `Energy` |
| `Mass * EquivalentDose` | `Energy` |

### Defined units

**Unit type:** `EquivalentDoseUnit`

**Base unit:** `BaseUnit` (`Sv`; sievert)

**SI base unit:** `SIBaseUnit` (`m²·s⁻²`; meter squared per second squared)

Composite factories: `CreateFrom(EnergyUnit, MassUnit)`, `CreateFrom(LengthUnit, TimeUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `RöntgenEquivalentMan` | `rem` | röntgen equivalent man | yes |  |
| `Sievert` | `Sv` | sievert | yes |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
