# 5-DOF Robotic Arm — SolidWorks CAD & Assembly

A 3D-printable 5-DOF robotic arm modeled and assembled in **SolidWorks 2023** for desktop pick-and-place prototyping. This repository includes the A3 assembly drawing, full Bill of Materials (BOM), neutral CAD exports (`.STEP` / `.STL`), and design verification notes for CAD internship and engineering portfolio review.

![Hero Render — 5-DOF Robotic Arm](renders/hero.png)

## Key Specifications
- **CAD Software:** SolidWorks 2023 (Part Modeling, Assembly, 2D Drawings, BOM)
- **Degrees of Freedom:** 5-DOF (Base/Waist, Shoulder, Elbow, Forearm/Wrist, Gripper)
- **Actuation:**
  - `3x MG995 / MG99555` high-torque servos (load-bearing joints)
  - `3x SG90` Tower Pro 9g micro servos (wrist & gripper)
- **Manufacturing Method:** 3D Printed (PLA) + off-the-shelf (OTS) servos & fasteners
- **Units:** Millimeters (MMGS)
- **Drawing Reference:** A3 Sheet (`Rev A`, `29/12/26`, `Scale 1:4` views / `1:3` isometric)

## Dimensions & Link Geometry
| Parameter | Value | Notes |
| :--- | :---: | :--- |
| Max Vertical Height (with base & gripper) | `470 mm` | Extended vertical envelope |
| Folded Height (Sheet 1 reference) | `144.74 mm` | Elbow/arm peak above base datum (prior draft `220.34 mm`) |
| Base Center to Shoulder Center | `13.91 mm` | Offset from rotation axis |
| Elbow Link Length | `130 mm` | Center-to-center |
| Forearm Link Length | `89.5 mm` | Center-to-center |
| Gripper Length | `140 mm` | Total gripper assembly length |
| Max Jaw Opening | `60 mm` | Maximum clearance between jaws |
| Grip Section Length | `32 mm` | Effective contact/grip surface |

## Bill of Materials (BOM)
| Item No. | Part / Component | Description | Qty | Type | Notes |
| :---: | :--- | :--- | :---: | :--- | :--- |
| 1 | `base` | Circular mounting base | 1 | 3D Printed (PLA) | Main grounded foundation |
| 2 | `MG99555` / `MG995` | High-torque metal-gear servo | 3 | Off-the-Shelf (OTS) | Base, shoulder & elbow actuation |
| 3 | `Part1^ROBO` | Base/joint structural bracket | 1 | 3D Printed (PLA) | Update with final bracket name |
| 4 | `waist` | Rotating waist mount | 1 | 3D Printed (PLA) | Couples base servo to arm |
| 5 | `elbow` | Main arm link | 1 | 3D Printed (PLA) | `130 mm` center-to-center |
| 6 | `forearm` | Secondary arm link | 1 | 3D Printed (PLA) | `89.5 mm` center-to-center |
| 7 | `wrist` | Wrist mounting bracket | 1 | 3D Printed (PLA) | Holds wrist servo & gripper |
| 8 | `SG90` Micro Servo | 9g Tower Pro micro servo | 3 | Off-the-Shelf (OTS) | Wrist pitch/roll & gripper drive |
| 9 | `Assem1` (Gripper) | Dual-jaw gripper sub-assembly | 1 | Sub-Assembly (PLA) | `140 mm` length, `60 mm` opening, `32 mm` grip |
| 10 | `Part2^ROBO` | Secondary link/servo bracket | 1 | 3D Printed (PLA) | Update with final bracket name |

## Visual Gallery
| Hero View (Assembled) | A3 Engineering Drawing |
| :---: | :---: |
| ![Hero](renders/hero.png) | ![Drawing](drawings/ROBO_Sheet1_Assembly.png) |

## Repository Structure
```text
├── renders/
│   └── hero.png                 # Isometric shaded hero view
├── drawings/
│   ├── ROBO_Sheet1_Assembly.pdf # Clean A3 assembly drawing export
│   └── ROBO_Sheet1_Assembly.png # PNG preview for README viewing
├── cad-neutral/
│   ├── ROBO.STEP                # Neutral assembly export
│   └── stl/                     # Printable STL files
├── bom/
│   └── BOM.csv                  # Structured Bill of Materials
└── README.md
```

## Verification & DFM Notes
- **Interference Detection:** Evaluated the full assembly in SolidWorks; resolved structural clashes and documented simplified servo-spline/fastener contacts.
- **3D-Print Readiness:** Sized servo pockets and brackets (including `body.SLDPRT`) for PLA print tolerances and fastener access.
- **Drafting Notes:** A3 assembly sheet (`ROBO_Sheet1_Assembly.pdf`) exported in `MMGS` with orthographic views, shaded isometric view, and BOM callouts; re-export directly from `.SLDDRW` to clear title-block filename overlap and trim duplicate balloon callouts before final submission.

## Author
**Vedant Wable** — B.E. Automation & Robotics (Dr. D. Y. Patil Institute of Technology, Pune)  
SolidWorks | Fusion 360 | Robotics CAD
