Welcome to the PLATiN wiki!

# PLATiN – SEEG / LiTT Planning and Trajectory Fusion

**PLATiN** is a set of Python modules for **3D Slicer** dedicated to the planning and export of stereotactic trajectories for:

- **LiTT (Laser Interstitial Thermal Therapy)**
- **SEEG (Stereo-Electroencephalography)**

The modules are designed to:
- generate trajectories from user-defined entry and target points,
- model physical devices (fibers, electrodes, contacts),
- generate necrosis volumes for LiTT,
- export fused trajectory volumes in **NIfTI** and **DICOM** formats.

All modules appear in 3D Slicer under the **PLATiN** category.

---

## Available Modules

### SEEG / LiTT Planner
Module name: **SEEG/LiTT Planner**

This module provides two planning modes:

#### LiTT mode
- Generates a trajectory between an entry and a target point
- Creates:
  - a trajectory line (Markups Line)
  - a fiber model (tube)
  - one or more necrosis models (ellipsoids aligned to the trajectory)
- Allows trajectory-based MPR visualization

#### SEEG mode
- Generates a trajectory between an entry and a target point
- Creates:
  - a shaft model (tube)
  - multiple electrode contacts (cylindrical models)
- Suggests a suitable number of contacts based on trajectory length
- Allows trajectory-based MPR visualization

---

### Trajectory Fusion
Module name: **Trajectory Fusion**

This module:
- reads entry/target points from a Markups Fiducial list,
- automatically matches them based on label naming,
- generates tube models representing trajectories,
- converts them to segmentations,
- fuses them into a reference volume,
- exports the result as:
  - NIfTI volumes
  - optionally reoriented RAS NIfTI volumes
  - optionally DICOM series

---

## Repository Contents

The repository contains the following Python modules:

- `SEEG_LiTT_Planner.py`  
  Main user interface and logic for SEEG and LiTT planning.

- `TrajectoryFromPoints.py`  
  Backend logic for LiTT trajectory generation and necrosis modeling.

- `TrajectoryFusion.py`  
  Logic and interface for trajectory fusion and NIfTI/DICOM export.

- `PLATiN_Launcher.py`  
  Launcher script for module initialization.

---

## General Workflow

1. Place **entry** and **target** fiducial points in 3D Slicer.
2. Assign labels according to the required naming convention.
3. Use **SEEG/LiTT Planner** to generate trajectories and models.
4. Optionally visualize trajectories using trajectory-based MPR.
5. Use **Trajectory Fusion** to export fused volumes in NIfTI or DICOM format.

---

## Important Notes

- All point detection is based **strictly on fiducial labels**.
- No automatic segmentation or image analysis is performed.
- The modules do not modify original volumes.
- All generated nodes can be overwritten if the corresponding option is enabled.

For details on naming conventions and step-by-step usage, see the dedicated Wiki pages.
