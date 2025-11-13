On this page, we describe semantic overlaps between the brake system product specification metamodel, and the SimuLink metamodel.

The overlaps described here are derived from analyzing the [Brake System repository](https://github.com/Yabbies/BrakesystemCaseStudy.git), and the [SimuLink metamodel developed for VIATRA](https://github.com/viatra/massif/tree/master/plugins/hu.bme.mit.massif.simulink/model).

## Overview

| `Brakesystem` Metaelement | `Simulink` Metaelement | Description |
|---------------------------|------------------------|-------------|
| `Brakesystem` | `SimulinkModel` | As all components of a brake system are contained in a `BrakeSystem`, all elements in the CAD drawing are contained in the Simulink`Model`. |
| `BrakeComponent` | `Block` or`Subsystem` | A `Block` describes a `BrakeComponent`. Alternatively, a `Subsystem`, which contains multiple `Blocks`, can be used to describe composite `BrakeComponents`. |
| `BrakeDisk` | `Block` | A single `BrakeDisk` is described by a `Block`. |
| `BrakePad` | `Block` | A `BrakePad` is described by a `Block.` |
| `BrakeHose` | `Block` | A `BrakeHose` is described by a `Block.` |
| `BrakeCaliper` | `Subsystem` | Since a `BrakeCaliper` contains `BrakePads`, it should correspond to a `Subsystem`. |
| `ABSSensor` | `Block` | A `ABSSensor`is described by a `Block.` |
| `EAttributes` of `BrakeComponents`  | `Parameter` | Instead of adding metaattributes to `Blocks` in the Simulink metamodel, we add `Parameters` to the Simulink models. |
