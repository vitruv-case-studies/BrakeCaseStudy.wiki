## Brakesystem

Root element representing a concrete brake system product specification.

Aggregates all brake components that belong to the system instance and provides system-level metadata (e.g., specification type and instance name).

### specificationType : EString

Classification of the brake system specification.

Used to distinguish different specification schemas, variants, or product lines.

### instanceName : EString

Human-readable name of the brake system instance.

Used as a stable display label and for cross-model alignment (e.g., linking to CAD/Simulink root elements).

### BrakeComponents : BrakeComponent [0..*] (containment)

Contained brake components that constitute the brake system.

Represents the component set of the system instance; each component carries its own product-specific attributes.

---

## BrakeComponent

Abstract supertype for all brake components.

Captures shared identification and specification attributes across component kinds and serves as the common base type for concrete components.

**Abstract**

### specificationType : EString

Classification of the component specification.

Used to indicate the component’s variant family or specification schema within a product line.

### OEM_number : EString

Original Equipment Manufacturer (OEM) part number.

Provides a stable part identifier for traceability, procurement, and cross-system integration.

### fittingPosition : EString

Installation position of the component in the vehicle.

Examples include front/rear and left/right positions, depending on the product context.

### id : EString

Component identifier within the brake system.

Used to reference the component across models and to ensure stable traceability.

---

## ABSSensor

ABS wheel speed sensor component.

Describes sensor characteristics relevant for product specification and integration.

**Extends:** BrakeComponent

### sensorType : EString

Type or category of the sensor.

Used to distinguish sensor variants (e.g., inductive vs. Hall, active vs. passive), depending on the catalog.

### fittingDepth : EInt

Depth at which the sensor is fitted.

Typically interpreted in millimeters and used to ensure correct mechanical integration.

### numberOfPins : EInt

Number of electrical connector pins.

Used for compatibility checks and harness integration.

### lengthInMM : EInt

Cable length of the sensor in millimeters.

Used for packaging constraints and installation feasibility.

---

## BrakeCaliper

Brake caliper component that clamps brake pads onto a brake disk to generate braking force.

Represents a composite component that may contain one or more brake pads and provides key geometric constraints.

**Extends:** BrakeComponent

### brakePads : BrakePad [0..*] (containment)

Brake pads contained in the caliper.

Represents the pads that belong to the caliper assembly in this specification.

### pistonDiameterInMM : EInt

Diameter of the caliper piston in millimeters.

Key parameter influencing braking force and compatibility with the brake disk and hydraulic system.

### brakeDiskThickness : EInt

Supported brake disk thickness in millimeters.

Constrains which brake disks are compatible with the caliper.

---

## BrakeHose

Brake hose that connects brake lines to brake components (e.g., caliper).

Specifies connection interface properties and length, capturing installation- and vehicle-specific variants.

**Extends:** BrakeComponent

### threadSize1 : EString

Thread specification at one end of the hose.

Used to ensure compatibility with mating connectors.

### threadSize2 : EString

Thread specification at the other end of the hose.

Used to ensure compatibility with mating connectors.

### lengthInMM : EInt

Hose length in millimeters.

Used for routing feasibility and packaging constraints.

---

## BrakeDisk

Brake disk (rotor) component.

Describes geometry, mounting pattern, thickness constraints, and ventilation properties relevant for mechanical compatibility.

**Extends:** BrakeComponent

### diameterInMM : EInt

Outer diameter of the brake disk in millimeters.

Primary geometric parameter for fit and braking performance.

### centeringDiameterInMM : EInt

Centering diameter in millimeters.

Used to align the disk on the wheel hub and ensure correct mounting.

### rimHoleNumber : EInt

Number of mounting holes.

Used for compatibility with wheel hub patterns.

### holeArrangementNumber : EInt

Pattern identifier for hole arrangement.

Used to distinguish standardized mounting patterns beyond simple hole count.

### boltHoleCircleInMM : EInt

Bolt hole circle diameter (PCD) in millimeters.

Defines the circle on which the mounting holes are arranged.

### brakeDiskThicknessInMM : EInt

Nominal brake disk thickness in millimeters.

Used for compatibility checks with calipers and pads.

### minimumThicknessInMM : EInt

Minimum allowable brake disk thickness in millimeters.

Represents the wear limit used for safety validation and maintenance planning.

### ventilated : EBoolean

Indicates whether the brake disk is ventilated.

Ventilated disks typically include internal channels for improved heat dissipation.

---

## BrakePad

Brake pad component providing friction material for braking.

Specifies dimensions and whether a wear warning indicator is present.

**Extends:** BrakeComponent

### wearWarning : EBoolean

Indicates whether the pad includes a wear warning feature.

Used for maintenance and safety-related configuration.

### heightInMM : EInt

Pad height in millimeters.

Used for geometric fit validation within the caliper.

### widthInMM : EInt

Pad width in millimeters.

Used for geometric fit validation and braking surface coverage.

### thicknessInMM : EInt

Pad thickness in millimeters.

Used for fit validation and wear-state reasoning.
