On this page, we describe semantic overlaps between the [CAD metamodel](../CAD-Meta-model), and the [SimuLink metamodel](../SimuLink-Metamodel-Documentation).

The overlaps described here are derived from analyzing the [Brake System repository](https://github.com/Yabbies/BrakesystemCaseStudy.git), and the [SimuLink metamodel developed for VIATRA](https://github.com/viatra/massif/tree/master/plugins/hu.bme.mit.massif.simulink/model).

## Overview

| `CAD` Metaelement | `Simulink` Metaelement | Description |
|---------------------------|------------------------|-------------|
| `CAD::Model` | `SimulinkModel` | As all components of a brake system are contained in a `BrakeSystem`, all elements in the CAD drawing are contained in the Simulink`Model`. |
| `CAD::NameSpace` | `Block` or`Subsystem` | A `Namespace` describes a `Block`. Alternatively, a `Subsystem`, which contains multiple `Blocks`, can be used to describe composite `BrakeComponents`.|
| `CAD:Parameter` | `SimuLink::Parameter` | A `CAD:Parameter` maps to a `SimuLink:Parameter`|

## Overlaps between CAD::Parameters and SimuLink::Parameter

Each Parameter of a `CAD::Namespace` maps to a  Parameter of `SimuLink::Block` by applying the following schema:

### 1. Typing

Depending on the Parameter type in a `CAD::Namespace`, we can determine the appropriate `SimuLink::Parameter` type:

| `CAD::Parameter` | `SimuLink::Parameter` |
|------------------|-------------|
| `StringParameter` | `string` |
| `NumericParameter` | `double`, `single`, `half`, `uint8`, `int8`, `uint16`, `int16`, `uint32`, `int32`, `uint64`, `int64` |
| `BooleanParameter` | `boolean` |

### 2. Names

The name of a CAD `parameter` is the `name` of an `SimuLink::Parameter`


### 3. Unit (NumberParameter)

The `unit` of a `NumberParameter` is derived from the `in(Unit)` suffix of the name of an `EAttribute`, and vice versa.

### 4. Values

The `value` of a `CAD::Parameter` is the value of a `SimuLink::Parameter`, and vice versa.
