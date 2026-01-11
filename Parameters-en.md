# Parameter Reference

[日本語版](Parameters)

Explanation of all KawaiiPhysics parameters.

---

## Table of Contents

- [Modify Target](#modify-target)
- [Physics Settings](#physics-settings)
- [Curve Data](#curve-data)
- [Limits (Collision)](#limits)
- [Bone Constraint (Experimental)](#bone-constraint-experimental)
- [External Force](#external-force)
- [World Collision](#world-collision)
- [External Force Presets](#external-force-presets)

---

## Modify Target

Configure which bones to control.

### Root Bone
Control the specified bone and all bones below it.

### Exclude Bones
Exclude the specified bone and all bones below it from control.

### Dummy Bone Length
If greater than 0, adds a dummy bone to the end of the control bones. Adding a dummy bone improves physics control of the end bone.

### Bone Forward Axis
Specifies the forward direction of the bone. Affects physics control and dummy bone placement.

---

## Physics Settings

Basic parameters for physics simulation.

### Damping
Damping of physical behavior. As the value is smaller, acceleration is more reflected in the physical behavior.
- **Recommended:** 0.1-0.3

### Stiffness
Stiffness of physical behavior. As the value is larger, pre-physics shape is more respected.
- **Recommended:** 0.05-0.2

### World Damping Location
Influence from movement in world coordinate system of Skeletal Mesh Component.
- **Recommended:** 0.5-0.8

### World Damping Rotation
Influence from rotation in world coordinate system of Skeletal Mesh Component.
- **Recommended:** 0.5-0.8

### Collision Radius
Radius of each bone's collision.

### Limit Angle
Rotational limitations in physical behavior. Setting the value properly can prevent erratic behavior.

### Target Frame Rate
Target frame rate for physics simulation.

### Warm Up Frames
Number of physics warm-up iterations. Used when you want to start/display after physics processing has settled down.

### Teleport Distance Threshold
If the movement amount of a SkeletalMeshComponent in one frame exceeds the set value, that movement will not be reflected in physics control. Used to prevent erratic behavior during teleportation.

### Teleport Rotation Threshold
If the rotation amount of SkeletalMeshComponent in one frame exceeds the set value, that rotation will not be reflected in physics control.

### Planar Constraint
Fix bones on the specified plane axis.

### Update Physics Settings In Game
Flag to update physics parameters of each bone every frame. Disabling this will slightly improve performance, but physics parameters cannot be changed during execution.

### Reset Bone Transform When Bone Not Found
Flag to reset Transform when the controlled bone is not found. Generally recommended to disable.

---

## Curve Data

Curve data to vary parameters based on bone position.

**Formula:**
```
Length from RootBone to specific bone / Length from RootBone to end bone
```
The curve value at this position (0.0-1.0) is multiplied with each parameter.

### Damping Curve Data
Corrects the Damping parameter.

### Stiffness Curve Data
Corrects the Stiffness parameter.

### World Damping Location Curve Data
Corrects the World Damping Location parameter.

### World Damping Rotation Curve Data
Corrects the World Damping Rotation parameter.

### Radius Curve Data
Corrects the Collision Radius parameter.

### Limit Angle Curve Data
Corrects the Limit Angle parameter.

---

## Limits

Collision settings.

### Spherical Limits
Spherical collision.

### Capsule Limits
Capsule collision.

### Planar Limits
Planar collision.

### Limits Data Asset
Collision settings (DataAsset version). Recommended when you want to reuse settings across AnimNodes or ABPs.

---

## Bone Constraint (Experimental)

Experimental feature to maintain distance between bones. Useful for skirts.

### Global Compliance Type
Stiffness type used in Bone Constraint.

### Constraint Iteration Count (Before Collision)
Number of Bone Constraint iterations before collision processing.

### Constraint Iteration Count (After Collision)
Number of Bone Constraint iterations after collision processing.

### Auto Add Child Dummy Bone Constraint
Flag to automatically process dummy bones when end bones are subject to BoneConstraint processing.

### Bone Constraints
Sets bone pairs to be processed by BoneConstraint. Used when you want to maintain distance between bones, such as skirts.

### Bone Constraints Data Asset
BoneConstraint settings (DataAsset version). Recommended when reusing settings across AnimNodes or ABPs.

---

## External Force

External force settings.

### Gravity
External forces (gravity, etc.).

### Enable Wind
Enable wind influence from WindDirectionalSource. Intended for use with Cloth and SpeedTree.

### Wind Scale
Wind influence from WindDirectionalSource.

### External Forces
External force presets. You can add custom presets in C++ (Instanced Struct).

### Custom External Forces
**Warning: VERY EXPERIMENTAL feature**

You can add custom presets in BP or C++ (Instanced Property).

**Important:** Will not work properly unless you click on AnimNode or compile ABP.

---

## World Collision

Collision detection settings for level geometry.

### Allow World Collision
Flag for collision detection with level collisions.

**Warning:** Enabling this will significantly increase physics processing load.

### Override Collision Params
Use custom collision settings in WorldCollision instead of SkeletalMeshComponent's collision settings.

### Ignore Self Component
Flag to ignore SkeletalMeshComponent's collision (PhysicsAsset) in WorldCollision.

### Ignore Bones
Ignore collision for specified bones in WorldCollision.

### Ignore Bone Name Prefix
Ignore collision for bones with specified prefix in WorldCollision.

---

## External Force Presets

Common settings and type-specific settings for external force presets.

### Common Settings

#### Apply Bone Filter
Specify bones to apply external force. Force will not be applied to unspecified bones.

#### Ignore Bone Filter
Specify bones to NOT apply external force.

#### External Force Space
Specify the space for external force.

#### Random Force Scale
Specify the range of random force scale.

### Basic
Basic external force preset.

- **Force Dir:** Direction of external force
- **Force Rate By Bone Length Rate:** Corrects Force Rate applied to each bone
- **Interval:** Interval for applying force

### Gravity
Gravity preset.

- **Force Rate By Bone Length Rate:** Corrects Force Rate applied to each bone
- **Use Character Gravity Direction:** Use CustomGravityDirection set on Character
- **Use Character Gravity Scale:** Use GravityScale set on Character

### Curve
Curve-based external force preset.

- **Force Curve:** Set external force that changes over time using a curve
- **Curve Evaluate Type:** Curve evaluation method
- **Substep Count:** Number of time divisions
- **Time Scale:** Scale of time
- **Force Rate By Bone Length Rate:** Corrects Force Rate applied to each bone

---

## Related Links

- [Quick Start](Quick-Start-en) - Basic setup
- [FAQ](FAQ-en) - Frequently asked questions
- [Tutorials](Tutorials-en) - Setup guides by use case
