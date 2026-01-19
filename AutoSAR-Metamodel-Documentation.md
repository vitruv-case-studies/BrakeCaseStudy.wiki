# Autosar Model Documentation

**Namespace URI:** `http://vitruv.tools/methodologisttemplate/autosar`  
**Namespace Prefix:** `autosar`

---

---

---

## ARObject *(abstract)*

Root abstract base class of all AUTOSAR model elements. Provides common metadata support.

### adminData : AdminData

**Containment:** true

---

## Identifiable *(abstract)*

Abstract AUTOSAR element that can be identified by a short name and optional UUID.

**Extends:** ARObject

### shortName : Identifier

**Multiplicity:** [1..1]

### uuid : UUID

---

## ARElement *(abstract)*

Abstract base class for all named AUTOSAR model elements that can be placed in packages.

**Extends:** Identifiable

---

## ARPackage

Container element used to organize AUTOSAR model elements hierarchically.

**Extends:** Identifiable

### elements : ARElement

**Multiplicity:** many  
**Containment:** true

### subPackages : ARPackage

**Multiplicity:** many  
**Containment:** true

---

## AdminData

Container for administrative and tool-specific metadata associated with AUTOSAR elements.

### sdgs : SDG

**Multiplicity:** many  
**Containment:** true

---

## SDG

Special Data Group used to group structured administrative key-value information.

### gid : AnySimpleType

**Multiplicity:** [1..1]

### sd : SD

**Multiplicity:** many  
**Containment:** true

---

## SD

Single administrative data entry represented as a key-value pair.

### key : AnySimpleType

**Multiplicity:** [1..1]

### value : AnySimpleType

---

## SwComponentType *(abstract)*

Abstract base class for all AUTOSAR software component types.

**Extends:** ARElement

### ports : PortProtoype

**Multiplicity:** many  
**Containment:** true

---

## RunnableEntity

Executable unit of behavior within a software component, typically mapped to a function.

**Extends:** Identifiable

---

## CompositionSwComponentType

Software component that composes other software component instances and connects them via connectors.
A CompositionSwComponentType aggregates SwComponentPrototypes (that in turn are typed by Sw
ComponentTypes) as well as SwConnectors for primarily connecting SwComponentPrototypes among
each others and towards the surface of the CompositionSwComponentType. By this means, hierarchical
structures of software-components can be created.

**Extends:** SwComponentType

### components : SwComponentPrototype

**Multiplicity:** many  
**Containment:** true

### connectors : Connector

**Multiplicity:** many  
**Containment:** true

---

## SwComponentPrototype

Instantiation of a software component type within a composition.

**Extends:** Identifiable

### type : SwComponentType

**Multiplicity:** [1..1]

---

## Connector *(abstract)*

Abstract base class for connections between software component ports.

**Extends:** Identifiable

---

## AssemblySwConnector

Connector that links a required port of one component instance to a provided port of another.
AssemblySwConnectors are exclusively used to connect SwComponentPrototypes in the context of a
CompositionSwComponentType.

**Extends:** Connector

### provider : PPortPrototype

### requester : RPortPrototype

---

## PortProtoype *(abstract)*

This abstract class provides the ability to become a required PortPrototype
Base class for the ports of an AUTOSAR software component.
The aggregation of PortPrototypes is subject to variability with the purpose to support the conditional
existence of ports.

---

## PPortPrototype

**Extends:** PortProtoype

---

## RPortPrototype

**Extends:** PortProtoype

---

## AtomicSwComponentType

**Extends:** SwComponentType

---

## AUTOSAR

### arpackage : ARPackage

**Multiplicity:** many  
**Containment:** true

### admindata : AdminData

**Containment:** true

---

## ApplicationSwComponentType

Atomic application software component defining ports and runnable entities.
The ApplicationSwComponentType is used to represent the application software.

**Extends:** AtomicSwComponentType

### runnables : RunnableEntity

**Multiplicity:** many  
**Containment:** true

---





