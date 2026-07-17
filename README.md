<div align="center">

<a href="https://github.com/The-Tompten/GROW-Bot">
  <img src="https://stardance.hackclub.com/rails/active_storage/blobs/proxy/eyJfcmFpbHMiOnsiZGF0YSI6MTY1OTQyLCJwdXIiOiJibG9iX2lkIn19--767f44c8cfd1be41b7463b49f69f930ba3248533/GROW%20(3).png" alt="Logo">
</a>

# GROW-Bot

### Garden Robot for Organic Work

\~~~
</div>
<div align="left">
GROW-Bot is an autonoumous 6-axis robotic system designed for watering, weeding, harvesting, and tending crops in a garden bed. Grow-bot traverses a U-shaped, 16ft x 10ft garden bed on a belt-driven trrail system, with a fully articulating toolhead mounted on a turreted, cantilevered superstructure.

---
> **50+ hours of development** | **18 devlogs** | Hack Club Stardance Hardware Project

> CAD: [**OnShape — Full Assembly**](https://cad.onshape.com/documents/390abd1fb5f3896f5522f133/w/4378e4e51b861d7af005b686/e/d9ffc3eff3a3ba5bd18e5954)

---
## Mechanical Architecture
### Traversal System (X₁ Axis)
- Belt-driven linear traversal along 1.5" aluminum rail tubes embedded in the garden bed structure, providing up to **120 inches** of travel
- Motor mount constructed from 1×1" 6061 aluminum box tube (1/8" wall) housing a stepper motor, drive pulley, and belt idlers
- Belt offset-shifted for optimal motor clearance

### Main Gantry (Bogie Assembly)
- Dual-bogie system using **12 custom 1" OD urethane rollers** on aluminum hubs, rotated **140° apart** for omnidirectional rail support and anti-rotation constraint
- Bogies 3D-printed in **PA6-CF Nylon** for high specific stiffness
- Main structural members: **60" of 6061 2×1" aluminum box tubing** + **32" of 1×1" aluminum box tubing**
- 8 internal crush blocks to prevent tube wall collapse at bolt locations
- Total gantry mass: ~15 lbs

### Turret (N₁ Axis — Azimuth Rotation)
- 180° azimuth rotation via **10 bearing stacks on shoulder screws** riding a CNC-machined aluminum azimuth gear ring
- Superstructure mounted to turret via 3/16"-wall 2×2" aluminum box tube with 1/4" through-bolts spanning both turret plates, braced with large aluminum gussets

### Cantilevered Superstructure
- Primary boom: 72" 2×2" 6061 aluminum box tube, cantilevered over one side of the rotating base
- Two 2×2" aluminum tubes form a triangular brace supporting the main beam — maximizes reach while minimizing crop interference
- Designed for compatibility with plants up to **36" tall** (tomato, pepper, bean varieties)
- Lightened using FRC-style pocketing to reduce rotational inertia on the cantilevered axis

### Core-XY Gantry (Y₁ / Z₁ Axes)
- Two-motor Core-XY motion system adapted from 3D printer architecture for the toolhead carriage
- Continuous belt loop: co-spinning motors → lateral (Y) translation; counter-spinning motors → vertical (Z) translation
- Carriage hub 3D-printed in **PA6-CF Nylon** with through-bolt bearing stacks for rigidity; bearings ride on 2×2" tube (lateral) and 1×1" tube (vertical)
- Belt termination and ratchet-based tensioning at the base of the 1×1" vertical rail tube
- Gearbox: top motor drives far pulley via dead-axle gear on a through hex axle; bottom motor directly powers the near pulley axle

### Differential Wrist (N₂ / N₃ Axes — Pitch & Roll)
- Two-stepper, chain-driven **differential bevel gearbox** for toolhead pitch and rotation
- 1/2" hex axle mounts the large bevel gear and floats the main carriage assembly on bearings
- Co-rotating motors → pitch; counter-rotating motors → roll/rotation
- Bevel gears generated using GearLabs; V1 prototype was 3D-printed for mechanism validation

## Electronics & Controls

| Component | Part |
|---|---|
| SBC | Raspberry Pi 5 (4GB) |
| Motion Controller | BTT Octopus Pro V1.1 (STM32H723) |
| Stepper Drivers | StepperOnline CL57T V4.1 (closed-loop) |
| PSU | Meanwell SE-200-48 (48V, 200W) |
| Enclosure | Joinfworld 16×11×6" ABS outdoor electrical box |

- Electronics enclosure mounted to the superstructure via four 3D-printed brackets and cable ties
- Coordinate variable system implemented in OnShape configurations for individual control of all **7 axes** (X₁, N₁, Y₁, Z₁, N₂, N₃, + toolhead)
- Motion planned for Klipper/Marlin-based firmware stack on the Octopus Pro

## CAD

Full parametric OnShape assembly with switchable configurations for:
- **Garden Bed** vs. **Greenhouse** superstructure
- Ground plane visibility toggle
- Crop/vegetation visibility toggle
- Independent axis position control via OnShape configuration variables (X₁, Y₁, Z₁, N₁, N₂, N₃)

| Sub-Assembly | Link |
|---|---|
| Full Robot Assembly | [OnShape](https://cad.onshape.com/documents/390abd1fb5f3896f5522f133/w/4378e4e51b861d7af005b686/e/d9ffc3eff3a3ba5bd18e5954) |
| Main Gantry + Electronics | [OnShape](https://cad.onshape.com/documents/8d54ab3f693759c26c124f5f/w/34ea5686d21ba8f71e85ee31/e/b80f1030390a106cef326737) |
| Core-XY Gantry TLA | [OnShape](https://cad.onshape.com/documents/6b2279d7a87ef805ecb8f459/w/d6ffe10b88e8d7100f0780cb/e/d37c2dfbf66b960c057b0bb3) |
| Superstructure TLA | [OnShape](https://cad.onshape.com/documents/23a57181f9d8606d82d9bda5/w/fc55db4d2f009c97a9fd43db/e/8317b18b0791b37b71c567eb) |
| Differential Wrist | [OnShape](https://cad.onshape.com/documents/ec74b50ccbf90ec7742c4816/w/a52668a0dae07bbf790dbf44) |
| Garden Bed TLA | [OnShape](https://cad.onshape.com/documents/4bd080b8039acbb39b208b45/w/209a2df136401b5c9419bc4a) |
| Turret Assembly | [OnShape](https://cad.onshape.com/documents/25573c718233e5e6432ad64d/w/f0f2588d0e4a92adace17211/e/0f8163a3d17c6fa0d4ea9297) |

## Materials

- Structural: 6061 aluminum box tubing (2×2", 2×1", 1×1" sections)
- 3D-printed components: PA6-CF Carbon Fiber Nylon
- Fasteners: M-series bolts, lock nuts, washers, blind rivets
- Wheels: Custom urethane rollers with press-fit internal bearings

---

[View CAD](https://cad.onshape.com/documents/390abd1fb5f3896f5522f133/w/4378e4e51b861d7af005b686/e/d9ffc3eff3a3ba5bd18e5954) ·
[View on Stardance](https://stardance.hackclub.com/projects/3245) ·
[Join Slack Channel #grow-bot](https://hackclub.enterprise.slack.com/archives/C0B7QL83DNY)

</div>
