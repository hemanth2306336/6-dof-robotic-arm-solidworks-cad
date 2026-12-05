# 6-dof-robotic-arm-solidworks-cad
6-DOF articulated industrial robotic arm with a serrated two-finger gripper modeled and constrained in SolidWorks.
# 6-DOF Articulated Industrial Robotic Arm & Gripper

**Tech Stack:** `SolidWorks (Part & Assembly Modules)` • `3D CAD Modeling` • `Kinematic Assembly` • `Mechanical Design`

---

## Project Overview

This repository showcases the complete 3D CAD design and kinematic assembly of a **6-Degree-of-Freedom (6-DOF) articulated industrial robotic manipulator** modeled from the ground up in **SolidWorks**. Inspired by modern six-axis serial manipulators used in automated pick-and-place, machine tending, and precision assembly lines, the design focuses on structural rigidity at high-moment joints, modular sub-assembly architecture, and realistic mechanical fastener detailing.

The model spans the full mechanical stack—from a heavy-duty gusseted mounting pedestal to a compact multi-axis wrist and a serrated two-finger end-effector—constrained with functional assembly mates to simulate smooth, collision-free joint articulation.

---

## CAD Renders & Multi-Angle Views

<img width="707" height="757" alt="Screenshot 2026-12-05 134710" src="https://github.com/user-attachments/assets/30596ef9-cb68-43f5-b8ff-22fbc9398638" />

<img width="1137" height="627" alt="Screenshot 2026-12-05 140343" src="https://github.com/user-attachments/assets/e5ed6fef-3539-4773-820f-c4002728e0b5" />

<img width="721" height="617" alt="Screenshot 2026-12-05 140508" src="https://github.com/user-attachments/assets/71bbdbc2-42fb-4885-9b62-37d1fb8b7a12" />

<img width="1298" height="782" alt="Screenshot 2026-12-05 140545" src="https://github.com/user-attachments/assets/fcd969c0-9c95-43e0-aa89-5a4a32a86191" />


---

## Subsystem Architecture & Mechanical Breakdown

### 1. Gusseted Pedestal Base & Turret Assembly (Axis 1)
* **Structural Foundation:** Designed a wide, circular flanged pedestal reinforced with radial external ribs (gussets) and perimeter mounting bolt bosses to resist overturning moments during full-reach extension.
* **Waist Rotation Interface:** Integrated a coaxial rotary turret housing seated above the base flange to provide smooth 360° base yaw rotation.

### 2. Shoulder & Lower Arm Linkage (Axis 2)
* **High-Torque Pivot Housing:** Modeled an offset shoulder clevis and cylindrical bearing housing secured with a circular multi-bolt flange ring to handle peak gravitational and inertial bending loads.
* **Contoured Lower Arm:** Sculpted a curved, variable-cross-section lower arm link that balances structural stiffness with reduced moving mass while providing clearance around the base turret.

### 3. Elbow & Forearm Assembly (Axes 3 & 4)
* **Articulated Elbow Joint:** Built a dual-sided clevis elbow interface with bolted bearing caps, connecting the lower arm to the upper forearm assembly.
* **Forearm Roll Housing:** Transitioned from a contoured structural elbow casing into a stepped cylindrical forearm shaft designed to house internal drive transmission components for axial roll rotation.

### 4. Compact 2-Axis Wrist Mechanism (Axes 5 & 6)
* **Precision Orientation Control:** Engineered a compact, low-profile wrist assembly combining a bifurcated pitch joint with a concentric tool-flange roll interface, enabling the end-effector to approach workpieces from arbitrary spatial orientations.

### 5. Serrated Two-Finger End-Effector
* **Mechanical Gripper:** Designed an articulated parallel-style two-jaw gripper mounted directly onto the wrist tool flange via a bolted adapter plate.
* **High-Friction Jaw Profile:** Modeled stepped, serrated gripping teeth along the inner jaw faces to maximize mechanical interlock and prevent part slippage during high-speed pick-and-place cycles.

---

## Kinematic Chain & Joint Configuration

| Axis / Stage | Joint Name | Motion Type | Primary Mechanical Role |
| :--- | :--- | :--- | :--- |
| **Axis 1** | Base / Waist | Revolute (Yaw) | Rotates the entire upper manipulator structure about the vertical pedestal axis |
| **Axis 2** | Shoulder | Revolute (Pitch) | Controls primary forward reach and vertical elevation of the lower arm |
| **Axis 3** | Elbow | Revolute (Pitch) | Extends or retracts the forearm assembly to adjust radial workspace reach |
| **Axis 4** | Forearm | Revolute (Roll) | Rotates the wrist housing coaxially along the forearm centerline |
| **Axis 5** | Wrist Pitch | Revolute (Pitch) | Tilts the end-effector mounting flange relative to the forearm axis |
| **Axis 6** | Wrist Roll | Revolute (Roll) | Controls final rotational alignment of the gripper jaws around the tool axis |
| **End-Effector** | 2-Jaw Gripper | Actuated Closure | Executes mechanical clamping and release of target payloads |

---

## CAD Modeling & Assembly Methodology

* **Modular Sub-Assembly Hierarchy:** Built individual links, bearing rings, housing caps, and gripper fingers as standalone parametric parts before organizing them into logical sub-assemblies (Base, Arm Linkage, Wrist, and End-Effector) for clean feature-tree management.
* **Kinematic Mating Strategy:** Applied **Concentric** and **Coincident** mates across all six rotary axes alongside **Width** and **Angle Limit** mates to replicate realistic joint stops and prevent link self-interference.
* **Design for Assembly (DFA) Detailing:** Incorporated bolted flange patterns, stepped shaft shoulders, and recessed fastener seats at every rotary interface to reflect practical manufacturing and maintenance access.

---

## Technical Specifications

| Parameter | Specification |
| :--- | :--- |
| **CAD Platform** | SolidWorks (Part, Assembly & Surfacing Modules) |
| **Manipulator Type** | 6-DOF Serial Articulated Robotic Arm |
| **End-Effector** | Serrated Two-Finger Mechanical Gripper |
| **Unit System** | MMGS (Millimeter, Gram, Second) |
| **Key Modeling Features** | Multi-Plane Lofts, Swept/Contoured Links, Circular Bolt Patterns, Kinematic Limit Mates |

---

## Planned Engineering Extensions

* **Static Structural FEA:** Evaluate Von Mises stress concentrations and tip deflection at the shoulder and elbow housings under worst-case full-reach payload conditions.
* **Motion & Trajectory Simulation:** Perform a SolidWorks Motion study to extract joint torque profiles across a standard pick-and-place duty cycle for servo-motor and harmonic-drive sizing.
