---
title: Semantic Overlaps Brake System/CAD
---
On this page, we describe semantic overlaps between the pairs of metamodels in the V-SUMM for a brake system.

## Brake System/CAD

The overlaps described here are derived from analyzing the [Brake System repository](https://github.com/Yabbies/BrakesystemCaseStudy.git).

### Overlaps between CAD parameters and attributes of BrakeComponents

Each (meta)attribute of a `BrakeComponent` can be mapped to a `CAD::Parameter` by applying the following schema

#### 1. Typing

Dependent on the `eAttributeType` of an `EAttribute` in a `BrakeComponent`, we can determine the appropriate `Parameter`:

| `eAttributeType` | `Parameter` |
|------------------|-------------|
| `EString` | `StringParameter` |
| `EInt` | `NumberParameter` |
| `EBoolean` | `BooleanParameter` |

#### 2. Names

The name of a CAD `parameter` is the `name` of an `EAttribute` that has been converted from `camelCase` into `Capital Case`:

1. Separate between each connected word in `camelCase`.
2. Let every word start with a capital letter.
3. Remove `in(Unit)` suffixes for `EAttributes` with `EInt` attribute type, if they have them.

In contrast, we get the `name` of each `EAttribute` from a `Parameter` like this:

1. Put the first word from the `name` into lower case.
2. Remove all whitespaces.
3. When `Parameter` is a `NumberParameter`, and `unit` is set, append `in` and the `unit` name.

#### 3. Unit (NumberParameter)

The `unit` of a `NumberParameter` is derived from the `in(Unit)` suffix of the name of an `EAttribute`.

#### 4. Values

The `value` of a `Parameter` is the value of an `EAttribute`, and vice versa.

### Brakesystem and CAD::Model

There is a 1-to-1 correspondence between `Brakesystem`s and CAD `Model`s.

### BrakeComponent and CAD::Namespace

- There is a 1-to-1 correspondence between each `BrakeComponent` and a CAD `Namespace`.
- `BrakeComponent.id == Namespace.id`.

| `BrakeComponent` | `CAD::Parameter` (Type, Name\[, Unit\]) |
|------------------|-----------------------------------------|
| specificationType | StringParameter("Specification Type") |
| OEM_number | StringParameter("OEM Number") |
| fittingPosition | StringParameter("Fitting Position") |

### BrakeDisc and CAD::NameSpace

| `BrakeDisc` | `CAD::Parameter` (Type, Name\[, Unit\]) |
|-------------|-----------------------------------------|
| diameterInMM | NumericParameter("Diameter", Unit.MM) |
| rimHoleNumber | NumericParmeter("Rim Hole Number", Unit.Count) |
| holeArrangementNumber | NumericParameter("Hole Arrangement Number") |
| boltHoleCirlceInMM | NumericParameter("Bolt Hole Circle", Unit.MM) |
| brakeDiskThicknessInMM | NumericParameter("Brake Disk Thickness", Unit.MM)  |
| mimimumThicknessInMM | NumericParameter("Minimum Thickness", Unit.MM) |
| ventillated | BooleanParameter("Ventillated") |

