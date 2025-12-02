On this page, we describe semantic overlaps between the [CAD metamodel](../CAD-Meta-model), and the [SimuLink metamodel](../SimuLink-Metamodel-Documentation).

The overlaps described here are derived from analyzing the [Brake System repository](https://github.com/Yabbies/BrakesystemCaseStudy.git), and the [SimuLink metamodel developed for VIATRA](https://github.com/viatra/massif/tree/master/plugins/hu.bme.mit.massif.simulink/model).

## Overview

| `CAD` Metaelement | `Simulink` Metaelement | Description |
|---------------------------|------------------------|-------------|
| `CAD::Model` | `SimulinkModel` | As all components of a brake system are contained in a `BrakeSystem`, all elements in the CAD drawing are contained in the Simulink`Model`. |
| `CAD::NameSpace` | `Block` or`Subsystem` | A `Namespace` describes a `Block`. Alternatively, a `Subsystem`, which contains multiple `Blocks`, can be used to describe composite `BrakeComponents`.|
| `CAD:Parameter` | `SimuLink::Parameter` | A `CAD:Parameter` maps to a `SimuLink:Parameter`|


