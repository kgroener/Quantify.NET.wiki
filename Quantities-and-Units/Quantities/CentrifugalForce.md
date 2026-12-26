# CentrifugalForce

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Centrifugal force is a fictitious force that appears to act on an object moving in a circular path.

**SI unit:** `N.rad`

### Practical use

Use `CentrifugalForce` for rotating-reference-frame and centrifugal-force calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

No additional cross-quantity operators are declared beyond the common generated operations.

### Defined units

**Unit type:** `CentrifugalForceUnit`

**Base unit:** `BaseUnit` (`g·m·rad·s⁻²`; gram meter radian per second squared)

**SI base unit:** `SIBaseUnit` (`g·m·rad·s⁻²`; gram meter radian per second squared)

Composite factories: `CreateFrom(ForceUnit, AngleUnit)`, `CreateFrom(MassUnit, LengthUnit, AngleUnit, TimeUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
