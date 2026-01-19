On this page, we describe semantic overlaps between the [AutoSAR metamodel](../AutoSAR-Meta-model), and the [SimuLink metamodel](../SimuLink-Metamodel-Documentation).

The overlaps described here are derived from analyzing the [AutoSAR Documentation1](https://www.autosar.org/fileadmin/standards/R21-11/FO/AUTOSAR_TPS_GenericStructureTemplate.pdf),[AutoSAR Documentation2](https://www.autosar.org/fileadmin/standards/R22-11/FO/AUTOSAR_TPS_XMLSchemaProductionRules.pdf), and the [SimuLink metamodel developed for VIATRA](https://github.com/viatra/massif/tree/master/plugins/hu.bme.mit.massif.simulink/model).

## Overview

| `AutoSAR` Metaelement | `Simulink` Metaelement | Description |
|---------------------------|------------------------|-------------|
| `AUTOSAR` | `SimulinkModel` | As all components of an AutoSAR Model are contained in `AutoSAR`, all elements of SimuLink are contained in the Simulink`Model`. |
| `AtomicSwComponentType` | `Block` | As an `AtomicSWComponentType` represents the smallest Unit of `SwComponentTypes`, it matches with the smallest unit of Simulink, which is a `Block` |
| `CompositeSwComponentType` | `Subsystem` | As a `CompositeSWComponentType` contains 1-* `SWComponentTypes`, the SimuLink `Subsystem` contains 1-* `Blocks` |


