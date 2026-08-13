> 📢 **The latest documentation has moved to the [KawaiiPhysics Portal](https://pafuhana1213.github.io/KawaiiPhysics-Portal/en/docs/guides). This page may be outdated.**

# Hair Physics Setup

[日本語版](Tutorial-Hair)

This tutorial explains how to set up hair physics.

---

## Prerequisites

- Completed [Quick Start](Quick-Start-en)
- SkeletalMesh with hair bones

---

## Settings by Hair Type

### Long Hair

Basic setup for long hair.

#### Reference Parameters

| Parameter | Reference | Description |
|-----------|-------------|-------------|
| Damping | 0.1-0.2 | Light sway |
| Stiffness | 0.05-0.1 | Soft movement |
| World Damping Location | 0.6-0.8 | Stability during movement |
| World Damping Rotation | 0.6-0.8 | Stability during rotation |
| Gravity | (0, 0, -0.5) | Light gravity |

#### Setup Steps

1. Set **Root Bone** to the hair root bone
2. Adjust basic parameters to values above
3. Set **Gravity** for natural draping
4. Add **Spherical Limits** to prevent head penetration if needed

---

### Ponytail

Setup for bundled hair.

#### Reference Parameters

| Parameter | Reference | Description |
|-----------|-------------|-------------|
| Damping | 0.15-0.25 | Slightly stiffer sway |
| Stiffness | 0.1-0.2 | Maintain shape |
| World Damping Location | 0.7-0.9 | Stable movement |
| Limit Angle | 30-60 | Rotation limit |

#### Tips

- Bundled hair needs higher **Stiffness** than long hair
- Use **Limit Angle** to prevent excessive sway
- Use **Spherical Limits** to prevent head penetration

---

### Twin Tails

Setup for two bundles on each side.

#### Setup Method

1. Use **separate KawaiiPhysics nodes** for left and right
2. Set corresponding **Root Bone** for each node
3. Parameters similar to ponytail

#### AnimGraph Structure

```
[Existing Animation] → [KawaiiPhysics (Left)] → [KawaiiPhysics (Right)] → [Final Animation Pose]
```

---

### Bangs

Setup for short hair.

#### Reference Parameters

| Parameter | Reference | Description |
|-----------|-------------|-------------|
| Damping | 0.2-0.3 | Quick settling |
| Stiffness | 0.15-0.25 | Strong shape retention |
| World Damping Location | 0.8-1.0 | Focus on stability |
| Dummy Bone Length | 5-10 | Improve end bone control |

#### Tips

- For short bone chains, use **Dummy Bone Length** to improve end bone control
- Higher **Stiffness** to maintain shape
- Use **Limit Angle** to prevent large sway

---

## Preventing Head Penetration

Set up collision to prevent hair from penetrating the head.

### Setting Up Spherical Limits

1. Add **Spherical Limits**
2. Set **Driving Bone** to head bone (e.g., `head`)
3. Adjust sphere position with **Offset**
4. Adjust sphere size with **Radius**

### Using Multiple Collisions

Place multiple spheres to cover the entire head:

- Top of head
- Back of head
- Sides of head (left and right)

---

## Using Curve Data

Use Curve Data to express different movement at hair root vs tip.

### Example: Softer Tips

**Stiffness Curve Data:**
- X=0.0 (root): Y=1.0
- X=1.0 (tip): Y=0.3

This makes roots stiff and tips soft.

### Example: Less Damping at Tips

**Damping Curve Data:**
- X=0.0 (root): Y=1.0
- X=1.0 (tip): Y=0.5

This makes tips sway more.

---

## Troubleshooting

### Hair is erratic

- Increase **World Damping** (0.8-1.0)
- Set **Limit Angle**
- Check **Teleport Distance Threshold**

### Hair is too stiff

- Lower **Stiffness**
- Lower **Damping**

### Hair penetrates head

- Add **Spherical Limits**
- Increase collision **Radius**
- Adjust collision **Offset**

---

## Related Links

- [Parameter Reference](Parameters-en) - All parameter details
- [FAQ](FAQ-en) - Frequently asked questions
- [Skirt Setup](Tutorial-Skirt-en)
