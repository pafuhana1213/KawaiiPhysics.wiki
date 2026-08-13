> 📢 **The latest documentation has moved to the [KawaiiPhysics Portal](https://pafuhana1213.github.io/KawaiiPhysics-Portal/en/docs/faq). This page may be outdated.**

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

**A:**
- **UE 5.3-5.7:** Full Support (v1.20.0)
- **UE 4.27:** Legacy Support (v1.11.1)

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

1. Use **Bone Constraint** (promoted to Production Ready in v1.19)
2. Chain multiple KawaiiPhysics nodes in series

### Q: Skirt penetrates legs

**A:** Use the **Sync Bone** feature added in v1.20. By synchronizing skirt bones with the movement of reference bones (legs), you can reduce penetration issues. No need for separate ControlRig or PoseDriver implementation.

Combining with collision (Capsule Limits) is more effective.

### Q: How to disable physics only during specific animations?

**A:** Use **AnimNotifyState: Set Alpha** added in v1.20. You can override the Alpha value of KawaiiPhysics during specific animation segments.

### Q: How do I use Curve data?

**A:** Curve data varies parameters based on position from Root Bone to tip.

- X-axis: 0.0 (Root Bone) to 1.0 (tip bone)
- Y-axis: Parameter multiplier

Example: To reduce damping at the tip with Damping Curve, set Y=1 at X=0, Y=0.5 at X=1.

### Q: Physics becomes erratic on elevators or moving platforms

**A:** Use the following features added in v1.19:

1. Change **Simulation Space** to World Space or Base Bone Space
2. Adjust movement influence with **Skeletal Component Movement Scale**

### Q: Physics goes crazy when character rotates 180 degrees suddenly

**A:** Change **Simulation Space** to World Space or Base Bone Space. The traditional Component Space couldn't handle large rotations within a single frame.

---

## Still Having Issues?

- Ask questions on [GitHub Discussions](https://github.com/pafuhana1213/KawaiiPhysics/discussions)
- Report bugs on [GitHub Issues](https://github.com/pafuhana1213/KawaiiPhysics/issues)
- Share on [#KawaiiPhysics](https://twitter.com/search?q=%23kawaiiphysics)
