# FAQ / Frequently Asked Questions

[日本語版](FAQ)

---

## General Questions

### Q: What's the difference between KawaiiPhysics and PhysicsAsset?

**A:** KawaiiPhysics is a lightweight physics simulation that doesn't use PhysicsAsset.

| Item | KawaiiPhysics | PhysicsAsset |
|------|---------------|--------------|
| Setup | Easy (AnimBP only) | Complex (requires PhysicsAsset) |
| Performance | Lightweight | Heavy |
| Accuracy | Simple | Physically accurate |
| Use Cases | Hair, skirts, accessories | Rigid body simulation, collision |

### Q: Can I use it commercially?

**A:** Yes. It's MIT Licensed, so commercial use is allowed.

### Q: What Unreal Engine versions are supported?

**A:** UE 4.27 and later. UE5 is fully supported.

---

## Setup Issues

### Q: Physics doesn't move at all

**A:** Check the following:

1. **Is Root Bone set correctly?**
   - Verify the bone name exists
   - Check for typos

2. **Is the node connected properly?**
   - Verify it's connected to Final Animation Pose

3. **Is the plugin enabled?**
   - Check in Edit > Plugins

4. **Are parameters set to extreme values?**
   - Try setting Damping and Stiffness to around 0.1

### Q: Works in preview but not in game

**A:** Check the following:

1. **Correct Animation Blueprint?**
   - Verify you're editing the AnimBP actually used in game

2. **Check Tick settings**
   - Ensure Tick is enabled in AnimBP settings

---

## Parameter Adjustment

### Q: Physics is erratic/chaotic

**A:** Adjust these parameters:

1. **Increase World Damping Location/Rotation**
   - Set to around 0.8-1.0

2. **Lower Teleport Distance Threshold**
   - Frequent teleport resets may be occurring

3. **Check Target Frame Rate**
   - Ensure it's not too different from actual framerate

### Q: Physics is too stiff

**A:** Try the following:

1. **Lower Stiffness** (0.01-0.05)
2. **Lower Damping** (0.05-0.1)

### Q: Physics is too soft / doesn't settle

**A:** Try the following:

1. **Increase Damping** (0.3-0.5)
2. **Increase Stiffness** (0.1-0.3)

---

## Collision Issues

### Q: Bones penetrate through body

**A:** Set up collision:

1. Add **Spherical Limits** or **Capsule Limits**
2. Place collision at body intersection areas
3. Set appropriate **Collision Radius**

### Q: Collision doesn't work

**A:** Check the following:

1. **Is Driving Bone set correctly?**
2. **Is Radius too small?**
3. **Is Offset position correct?**

---

## Performance

### Q: How to reduce processing load?

**A:** Try the following:

1. **Disable Update Physics Settings In Game**
   - Disable if not changing parameters during gameplay

2. **Disable World Collision**
   - Turn off `Allow World Collision` if not needed

3. **Use Exclude Bones to skip unnecessary bones**
   - Exclude bones that don't need physics

4. **Shorten bone chains**
   - Reduce the number of simulated bones if possible

### Q: Can I change settings per LOD?

**A:** There's no direct LOD support currently. Control parameters based on LOD level via Blueprint or AnimBP logic.

---

## Other

### Q: How to add wind effects?

**A:** Configure in the External Forces section:

1. Adjust gravity direction with **Gravity**
2. Add world space forces with **External Forces**
3. For custom implementation, use **Custom External Forces** (experimental)

### Q: How to link multiple physics objects?

**A:** Options include:

1. Use **Bone Constraint** (experimental feature)
2. Chain multiple KawaiiPhysics nodes in series

### Q: How do I use Curve data?

**A:** Curve data varies parameters based on position from Root Bone to tip.

- X-axis: 0.0 (Root Bone) to 1.0 (tip bone)
- Y-axis: Parameter multiplier

Example: To reduce damping at the tip with Damping Curve, set Y=1 at X=0, Y=0.5 at X=1.

---

## Still Having Issues?

- Ask on [GitHub Issues](https://github.com/pafuhana1213/KawaiiPhysics/issues)
- Share on [#KawaiiPhysics](https://twitter.com/search?q=%23kawaiiphysics)
