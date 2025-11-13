---
title: 'Semantic Overlaps: Brake System - Simulink'
---

On this page, we describe semantic overlaps between the brake system product specification metamodel, and the SimuLink metamodel.

The overlaps described here are derived from analyzing the [Brake System repository](https://github.com/Yabbies/BrakesystemCaseStudy.git), and the [SimuLink metamodel developed for VIATRA](https://github.com/viatra/massif/tree/master/plugins/hu.bme.mit.massif.simulink/model).

## Overview

| `Brakesystem` Metaelement | `Simulink` Metaelement | Description |
|---------------------------|------------------------|-------------|
| `Brakesystem` | `SimulinkModel` | As all components of a brake system are contained in a `BrakeSystem`, all elements in the CAD drawing are contained in the Simulink`Model`. |
| `BrakeComponent` | `Block` or`Subsystem` | A `Block` describes a `BrakeComponent`. Alternatively, a `Subsystem`, which contains multiple `Blocks`, can be used to describe composite `BrakeComponents`. See [here](#brakecomponent-and-block). |
| `BrakeDisk` | `Block` | A single `BrakeDisk` is described by a `Block`. See [here](#brakedisk-and-block)|
| `BrakePad` | `Block` | A `BrakePad` is described by a `Block.` See [here](#brakepad-and-block)|
| `BrakeHose` | `Block` | A `BrakeHose` is described by a `Block.` See [here](#brakehose-and-block) |
| `BrakeCaliper` | `Subsystem` | Since a `BrakeCaliper` contains `BrakePads`, it should correspond to a `Subsystem`. See [here](#brakecaliper-and-block)|
| `ABSSensor` | `Block` | A `ABSSensor`is described by a `Block.` See [here](#abssensor-and-block)|
| `EAttributes` of `BrakeComponents` | `Parameter` | Instead of adding metaattributes to `Blocks` in the Simulink metamodel, we add `Parameters` to the Simulink models. See [here](#overlaps-between-simulink-parameters-and-brakecomponent-attributes)|

## Overlaps between `Simulink::Parameter`s and `BrakeComponent` attributes

Each (meta)attribute of a `BrakeSystem::BrakeComponent` maps to a `Simulink::Parameter` by applying the following schema:

### 1. Typing

Depending on the `eAttributeType` of an `EAttribute` in a `BrakeComponent`, we can determine the appropriate `type`:

| `eAttributeType` | `type` |
|------------------|--------|
| `EString` | `string` |
| `EInt` | `int32` |
| `EBoolean` | `boolean` |

### 2. Names

The name of a Simulink `parameter` is derived from the `name` of the `EAttribute`. Remove `in(Unit)` suffixes for `EAttributes` with `EInt` attribute type, if they have them.

In contrast, we get the `name` of each `EAttribute` from a `Parameter`. When `Parameter` has `int32` as type, append `in` and the `unit` name.

### 3. Values

- The `value` of a `Parameter` is the string representation of the value for an `EAttribute`.
- The value of an `EAttribute` is the converted `value` of a \`Parameter.

## `Brakesystem` and `SimulinkModel`

- There is a 1-to-1 mapping between a `Brakesystem` and `SimulinkModel`.
- `Brakesystem.instanceName == SimulinkModel.name`.

## `BrakeComponent` and `Block`

- A `BrakeComponent` `component` can correspond a single `Block` in `Simulink`, or a `Subsystem` that contains other `Blocks`.
  + Whether a `Block` or `Subsystem` is chosen, normally depends on the simulation engineer. For example, an `ABSSensor` can correspond to a `Block`, but also to a `Subsystem`, if it should contain other `Blocks`, e.g. for its subcomponents.
  + For a `BrakeCaliper` `caliper`, we say that it must always correspond to a `Subsystem` `sys`, and the `BrakePads` of `caliper` must correspond to `Blocks` contained in `sys`.
  + By default, we assume that `component` corresponds to a single `Block`.
- `BrakeComponent.id == Block.name`.
- The `EAttributes` defined for `component` correspond to `Parameters` contained by `block`:

| `BrakeComponent` | `Simulink::Parameter` (Type, Name) |
|------------------|------------------------------------|
| specificationType | Parameter('string', 'Specification Type') |
| OEM_number | Parameter('string', 'OEM Number') |
| fittingPosition | Parameter('string', 'Fitting Position') |

## `BrakeDisk` and `Block`

- A `BrakeDisk` `bd` corresponds to a block `bdBlock`.
- The `EAttributes` defined for `bd` correspond to `Parameters` contained by `bdBlock`:

| `BrakeDisk` | `Simulink::Parameter` (Type, Name) |
|-------------|------------------------------------|
| diameterInMM | Parameter(`int32`, "Diameter") |
| centeringDiameterInMM | Parameter(`int32`, "Centering Parameter") |
| rimHoleNumber | Parameter(`int32`, "Rim Hole Number") |
| holeArrangementNumber | Parameter(`int32`, "Hole Arrangement Number") |
| boltHoleCircleInMM | Parameter(`int32`, "Bolt Hole Circle") |
| brakeDiskThicknessInMM | Parameter(`int32`, "Brake Disk Thickness") |
| mimimumThicknessInMM | Parameter(`int32`, "Minimum Thickness") |
| ventillated | Parameter('boolean', "Ventillated") |

## `BrakeCaliper` and `Subsystem`

- A `BrakeCaliper` `bc` corresponds to a `Subsystem` `sysBC`.
- The `EAttributes` defined for `bc` correspond to `Parameters` contained by `sysBC`:

| `BrakeCalipher` | `Simulink::Parameter` (Type, Name) |
|-----------------|------------------------------------|
| pistionDiameterInMM | Parameter(`int32`, "Piston Diameter") |
| brakeDiskThicknessInMM | Parameter(`int32`, "Brake Disk Thickness") |

## `BrakePad` and `Block`

- A `BrakePad` `bPad` corresponds to a `Block` `blockBPad`.
- The `EAttributes` defined for `bPad` correspond to `Parameters` contained by `blockBPad`:

| `BrakePad` | `Simulink::Parameter` (Type, Name) |
|------------|------------------------------------|
| heightInMM | Parameter(`int32`, "Height") |
| widthInMM | Parameter(`int32`, "Width") |
| thicknessInMM | Parameter(`int32`, "Thickness") |
| wearWarning | Parameter(`int32`, "Wear Warning") |

## `BrakeHose` and `Block`

- A `BrakeHose` `bHose` corresponds to a `Block` `blockBHose`.
- The `EAttributes` defined for `bHose` correspond to `Parameters` contained by `blockBHose`:

| `BrakeHose` | `Simulink::Parameter` (Type, Name) |
|-------------|------------------------------------|
| threadSize1 | Parameter(`string`, "Thread 1", Unit.MM) |
| threadSize2 | Parameter(`string`, "Thread 2", Unit.MM) |
| lengthInMM | NumericParameter("Length", Unit.MM) |

## `ABSSensor` and `Block`

- An `ABSSensor` `sensor` corresponds to a `Block` `blockSensor`.
- The `EAttributes` defined for `sensor` correspond to `Parameters` contained by `blockSensor`:

| `ABSSensor` | `Simulink::Parameter` (Type, Name) |
|-------------|------------------------------------|
| sensorType | Parameter(`string`, "Sensor Type") |
| fittingDepth | Parameter(`int32`, "Fitting Depth") |
| numberOfPins | Parameter(`int32`, "Number of Pins") |
| lengthInMM | Parameter(`int32`, "Length") |

- If a `Block` corresponding to an `ABSSensor` is created, said block could also have an `OutPort` that represents the output of the `ABSSensor`, but this is not required.