> 📢 **The latest documentation has moved to the [KawaiiPhysics Portal](https://pafuhana1213.github.io/KawaiiPhysics-Portal/en/docs/guides). This page may be outdated.**

# Tutorials

[日本語版](Tutorials)

KawaiiPhysics setup guides by use case.

---

## Getting Started

If you haven't used KawaiiPhysics before, please see [Quick Start](Quick-Start-en) first.

---

## Tutorials by Use Case

### [Tips - Recommended Features](Tips-en)

Useful features and techniques.

- Dummy Bone - Improve end bone control
- Curve Data - Vary parameters by bone position
- Bone Constraint - Maintain bone chain distance
- Sync Bone - Penetration countermeasures
- External Forces - External force presets

### [Hair Physics Setup](Tutorial-Hair-en)

How to set up hair physics.

- Long hair
- Ponytail
- Twin tails
- Bangs

### [Skirt Physics Setup](Tutorial-Skirt-en)

How to set up skirt physics.

- Basic skirt setup
- Maintaining bone distance with Bone Constraint
- Preventing leg penetration

### [Accessories Physics Setup](Tutorial-Accessories-en)

How to set up other physics objects.

- Earrings
- Ribbons & Capes
- Tails
- Weapons (swords, staffs, etc.)

---

## Advanced Techniques

### Performance Optimization

Techniques to reduce processing load:

1. **Disable Update Physics Settings In Game**
   - Disable if not changing parameters during runtime

2. **Use World Collision only when needed**
   - Disable if environment interaction isn't required

3. **Exclude unnecessary bones with Exclude Bones**

4. **Shorten bone chains**
   - Reduce the number of simulated bones when possible

### Linking Multiple Physics Objects

When using multiple KawaiiPhysics nodes:

1. Chain multiple KawaiiPhysics nodes in series in AnimGraph
2. Place nodes you want processed first upstream
3. Set different Root Bones for each node

---

## Related Links

- [Quick Start](Quick-Start-en) - Basic setup
- [Parameter Reference](Parameters-en) - Detailed explanation of all parameters
- [FAQ](FAQ-en) - Frequently asked questions
