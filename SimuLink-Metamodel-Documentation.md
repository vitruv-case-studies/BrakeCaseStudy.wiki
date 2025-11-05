# Simulink Model Documentation

**Namespace URI:** `http://vitruv.tools/methodologisttemplate/simulink`  
**Namespace Prefix:** `simulink`

---

## SimulinkElement *(abstract)*

This EClass represents the abstract supertype of elements in Simulink systems that can be identified uniquely with a fully qualified name consisting of a name and a qualifier.

### simulinkRef : IdentifierReference

**Containment:** true

### name : EString

---

## Block

This EClass represents the basic building block of Simulink systems. Each block has properties, ports and
 can refer to a source block that was used as the template from a library to create the element.

The properties are not a map, so the block may have multiple properties with the same name, or even same name-value pair.

The different type of ports are accessible through computed filtered lists.

**Extends:** SimulinkElement

### parameters : Parameter

**Multiplicity:** many  
**Containment:** true

### ports : Port

**Multiplicity:** many  
**Containment:** true

### trigger : Trigger

The values are computed by filtering Trigger ports from the values of the ports feature.

**Derived:** true  
**Transient:** true  
**Volatile:** true  
**Changeable:** false

### enabler : Enable

The values are computed by filtering Enable ports from the values of the ports feature.

**Derived:** true  
**Transient:** true  
**Volatile:** true  
**Changeable:** false

### contains : InPort

The values are computed by filtering Inports from the values of the ports feature.

**Multiplicity:** many  
**Transient:** true  
**Volatile:** true  
**Changeable:** false

### outports : OutPort

The values are computed by filtering Outports from the values of the ports feature.

**Multiplicity:** many  
**Derived:** true  
**Transient:** true  
**Volatile:** true  
**Changeable:** false

### parent : SubSystem

### sourceBlock : Block

The value of the reference is computed by finding the element with the same name and qualifier as stored in the sourceBlockRef.

b{Validation}
 * WARN: Cannot find block specified by source block reference.

**Derived:** true  
**Transient:** true  
**Volatile:** true  
**Changeable:** false

### sourceBlockRef : LibraryLinkReference

**Containment:** true

---

## Port *(abstract)*

This EClass represents the abstract supertype of block ports that are used for allowing data communication and signaling between blocks.

The properties are not a map, so the port may have multiple properties with the same name, or even same name-value pair.

**Extends:** SimulinkElement

### container : Block

### portBlock : PortBlock

### parameters : Parameter

**Multiplicity:** many  
**Containment:** true

---

## Parameter

This EClass represents properties of #{simulink.Block} elements. Each property has a name, a type and a value.
The value is stored as a character string but is validated based on the type.
It also stores a readOnly flag about the parameter.

### name : EString

### type : EString

### value : EString

b{Validation}
 * ERROR: Value type is not compatible with property type.

### readOnly : EBoolean

---

## InPort

This EClass represents an inport of a #{simulink.Block}.

See @{http://www.mathworks.com/help/simulink/slref/inport.html}

**Extends:** Port

### connection : SingleConnection

---

## OutPort

This EClass represents an outport of a #{simulink.Block}.

See @{http://www.mathworks.com/help/simulink/slref/outport.html}

**Extends:** Port

### connection : Connection

---

## Connection *(abstract)*

This EClass represents the connection between #{simulink.Block} elements in order to transfer data from an outport to one or more inports.

**Extends:** SimulinkElement

### lineName : EString

### outport : OutPort

---

## Trigger

This EClass represents a trigger port of a #{simulink.Block}.

See @{http://www.mathworks.com/help/simulink/slref/trigger.html}

**Extends:** InPort

### triggerType : TriggerType

### statesWhenEnabling : EnableStates

---

## Enable

This EClass represents an enable port of a #{simulink.Block}.

See @{http://www.mathworks.com/help/simulink/slref/enable.html}

**Extends:** InPort

### statesWhenEnabling : EnableStates

---

## BusSelector

This EClass represents a bus selector block that separates the signals from the bus received on its inport into its outports.
Since it is possible to select only some of the signals and even embedded signals from a bus inside the bus,
 mapping entries (#{simulink.BusSignalMapping}) are used to indicate which outport (mappingTo) selects which signals originating from a given outport (mappingFrom).

The outputAsBus attribute is true if the selected signals are bundled into a bus and placed on a single outport.

See @{http://www.mathworks.com/help/simulink/slref/busselector.html}

**Extends:** BusSpecification

### mappings : BusSignalMapping

**Multiplicity:** many  
**Containment:** true

### outputAsBus : EBoolean

### busCreator : BusSpecification

This reference points to the creator of the incoming bus signal.
 Either a bus creator or a bus selector with outputAsBus = true.
 Always determined as backward navigation on signals is deterministic.

---

## BusCreator

This EClass represents a bus creator block that bundles the signals on its inports into a bus on its outport.

See @{http://www.mathworks.com/help/simulink/slref/buscreator.html}

**Extends:** BusSpecification

---

## Goto

The Goto block passes its input to its corresponding #{simulink.From} blocks.
 From and #{simulink.Goto} blocks allow you to pass a signal from one block to another without actually connecting them.

See @{http://www.mathworks.com/help/simulink/slref/goto.html}

**Extends:** VirtualBlock

### fromBlocks : From

**Multiplicity:** many

### tagVisibility : TagVisibility

### gotoTag : EString

---

## VirtualBlock *(abstract)*

This EClass represents the abstract supertype of blocks that do not explicitly affect the simulation of the Simulink system.
These blocks are called virtual and are added as syntactic sugar, for example #{simulink.Goto} and #{simulink.From} can be used 
instead of a direct #{simulink.Connection} to connect blocks.

**Extends:** Block

---

## From

The From block accepts a signal from a corresponding #{simulink.Goto} block, then passes it as output.
 The data type of the output is the same as that of the input from the Goto block.
 From and Goto blocks allow you to pass a signal from one block to another without actually connecting them.

See @{http://www.mathworks.com/help/simulink/slref/from.html}

**Extends:** VirtualBlock

### gotoBlock : Goto

---

## SimulinkModel

This EClass represents the root of an imported Simulink system that contains blocks. The version and file path informations are stored to allow change management. The library attribute stores whether the model was a library or a regular model in Matlab.

**Extends:** SimulinkElement

### version : EString

**Multiplicity:** [1..1]

### contains : Block

**Multiplicity:** many  
**Containment:** true

### file : EString

### library : EBoolean

### connection : Connection

**Multiplicity:** many  
**Containment:** true

---

## MultiConnection

This EClass represents a connection between a single #{simulink.OutPort} and multiple #{simulink.InPort}.
Each inport is connected by a #{simulink.SingleConnection} contained by this connection.

**Extends:** Connection

### connections : SingleConnection

**Multiplicity:** many  
**Containment:** true

---

## SingleConnection

This EClass represents a simple connections between a single #{simulink.OutPort} and a single #{simulink.InPort}.
The outport can be identified either through the from reference or through the parent #{simulink.MultiConnection}.

**Extends:** Connection

### parent : MultiConnection

### inport : InPort

---

## PortBlock *(abstract)*

This EClass represents the abstract supertype of blocks that represent ports of a subsystem.

**Extends:** VirtualBlock

### port : Port

---

## OutPortBlock

This EClass represents a port block of a #{simulink.OutPort} with an inport that can be used by blocks inside the subsystem.

See @{http://www.mathworks.com/help/simulink/slref/outport.html}

**Extends:** PortBlock

---

## InPortBlock

This EClass represents a port block of a #{simulink.InPort} with an outport that can be used by blocks inside the subsystem.

See @{http://www.mathworks.com/help/simulink/slref/inport.html}

**Extends:** PortBlock

---

## TriggerBlock

This EClass represents a port block of a #{simulink.Trigger} port with an outport that can be used by blocks inside the subsystem.

See @{http://www.mathworks.com/help/simulink/slref/trigger.html}

**Extends:** InPortBlock

---

## EnableBlock

This EClass represents a port block of a #{simulink.Enable} port with an outport that can be used by blocks inside the subsystem.

See @{http://www.mathworks.com/help/simulink/slref/enable.html}

**Extends:** InPortBlock

---

## SimulinkReference *(abstract)*

This abstract EClass represents a reference for a Simulink element. The identifier is a fully qualified
 name constructed from a qualifier (the fully qualified name of the parent of the element) and a name.
Since a #{simulink.SimulinkElement} can be identified based on its fully qualified name, it is possible
 to reference an element by cloning and storing the reference instead of a direct link to the element itself.

### element : SimulinkElement

### name : EString

### qualifier : EString

### Operations

#### getFQN() : EString

---

## GotoTagVisibility

The Goto Tag Visibility block defines the accessibility of #{simulink.Goto} block tags that have scoped visibility.
 The tag specified as the Goto tag parameter is accessible by #{simulink.From} blocks in the same subsystem that contains the Goto Tag Visibility block and in subsystems below it in the model hierarchy.

See @{http://www.mathworks.com/help/simulink/slref/gototagvisibility.html}

**Extends:** VirtualBlock

### gotoBlock : Goto

---

## SubSystem

This EClass represents a Simulink block that may contain subblocks that specify its internal structure and behavior.

See @{http://www.mathworks.com/help/simulink/slref/subsystem.html}

**Extends:** Block

### subBlocks : Block

**Multiplicity:** many  
**Containment:** true

### tag : EString

---

## EnableStates

This EEnum represents the possible settings of a #{simulink.Enable} port for specifying what happens to the states of blocks in the enabled system upon disabling.

See @{http://www.mathworks.com/help/simulink/slref/enable.html}

### Enum Values

- **Held** (value: 0)
- **Reset** (value: 1)
- **Inherit** (value: 2)

---

## TriggerType

This EEnum represents the possible events that can trigger the execution of a subsystem with a #{simulink.Trigger} port.

See @{http://www.mathworks.com/help/simulink/slref/trigger.html}

### Enum Values

- **Rising** (value: 0)
- **Falling** (value: 1)
- **Either** (value: 2)
- **FunctionCall** (value: 3)

---

## TagVisibility

The Tag Visibility is a parameter of #{simulink.Goto} blocks to determine the location of #{simulink.From} blocks that access the signal.

See @{http://www.mathworks.com/help/simulink/slref/goto.html}

### Enum Values

- **Local** (value: 0)
- **Scoped** (value: 1)
- **Global** (value: 2)

---

## ModelReference

This EClass represents a #{simulink.SimulinkModel} included as a block in this model.

See @{http://www.mathworks.com/help/simulink/slref/model.html}

**Extends:** Block

### referencedModel : SimulinkModel

The value of the reference is computed by finding the model with the same name and qualifier as stored in the modelRef.

b{Validation}
 * WARN: Cannot find model specified by model reference.

**Derived:** true  
**Transient:** true  
**Volatile:** true  
**Changeable:** false

### modelRef : IdentifierReference

**Containment:** true

---

## BusSpecification *(abstract)*

This EClass is an abstract supertype for blocks that handle bus signals. A bus signal is used for bundling a set of signals 
into one signal to reduce the number of ports and connections required in the model.

**Extends:** Block

---

## BusSignalMapping

This EClass represents a signal mapping entry in the #{simulink.BusSelector} to define which signals are selected from a bus.

### selector : BusSelector

### mappingFrom : OutPort

b{Validation}
 * ERROR: Selected port is not an outport of a signal bundled in the bus
 * ERROR: Multiple mappings from the same outport

### mappingTo : OutPort

b{Validation}
 * ERROR: Selected port is not an outport of selector
 * ERROR: Multiple mappings to the same outport

### mappingPath : EString

### incomplete : EBoolean

A true value indicates that the mappingFrom OutPort is not the real source of the selected signal, when the actual source is not part of the model.

---

## LibraryLinkReference

This is a specific class used for representing links to Simulink elements.

**Extends:** SimulinkReference

### disabled : EBoolean

Disabled links mean that the block was originally copied from a library but it was modified later.

---

## IdentifierReference

This is a specific class used as a unique identifier for Simulink elements.

**Extends:** SimulinkReference

---

## State

This EClass represents a stateport of a #{simulink.Block}.

See @{https://www.mathworks.com/help/simulink/slref/integrator.html#f7-890704.f7-1513490}

**Extends:** OutPort

---

