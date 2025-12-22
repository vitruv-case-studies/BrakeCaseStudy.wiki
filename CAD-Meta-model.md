# Cad Model Documentation

**Namespace URI:** `http://www.example.org/cad`  
**Namespace Prefix:** `cad`

---

## CAD_Model

Root element of the CAD parameter model.

### id : EString

Unique identifier of the CAD model instance.

### name : EString

Human-readable name of the CAD model.

### namespaces : Namespace

Namespaces contained in this CAD model.

Each namespace groups parameters that belong to a common semantic or functional context.

**Multiplicity:** many  
**Containment:** true

---

## Namespace

Logical grouping of related parameters.

Namespaces organize parameters by semantic or functional context (e.g., a brake component has one namespace) and support modularization and traceability when synchronizing with external systems.

### id : EString

Unique identifier of the namespace.

### name : EString

Human-readable name of the namespace.

### description : EString

Textual description of the namespace.

Provides additional documentation and context for parameter grouping.

### parameters : Parameter

Parameters contained in this namespace.

Represents all configurable or measurable properties belonging to this context.

**Multiplicity:** many  
**Containment:** true

---

## Parameter

Abstract base class for all parameters.

Defines common metadata for configurable or measurable properties that influence the CAD model and may be synchronized with external data sources.

### id : EString

Unique identifier of the parameter.

### name : EString

Human-readable name of the parameter.

### description : EString

Textual description of the parameter.

Provides semantic context and documentation for interpretation and validation.

---

## NumericParameter

Numeric parameter with an associated unit.

Used for measurable quantities (e.g., lengths, sizes) that directly influence CAD geometry and require unit-aware consistency handling.

**Extends:** Parameter

### value : EFloat

Numeric value of the parameter.

### unit : Unit

Unit associated with the numeric value.

---

## StringParameter

Textual parameter with an optional unit.

Used for descriptive or categorical values that influence the CAD model indirectly, such as material names or configuration labels.

**Extends:** Parameter

### value : EString

Textual value of the parameter.

### unit : Unit

Optional unit associated with the value.

---

## BooleanParameter

Boolean configuration parameter.

Represents binary decisions that enable or disable features or variants within the CAD model.

**Extends:** Parameter

### value : EBoolean

Boolean value of the parameter.

---

## Unit

Set of supported units for parameter values.

Provides standardized measurement units to ensure consistent interpretation and integration of parameters from different data sources.

### Enum Values

- **MM** (value: 0)
- **CM** (value: 1)
- **NM** (value: 2)
- **UM** (value: 3)
- **M** (value: 4)
- **INCH** (value: 10)
- **FT** (value: 11)
- **COUNT** (value: 20)

---

