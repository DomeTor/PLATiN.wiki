# Installation

PLATiN modules are designed to run inside **3D Slicer** using the Python scripted module framework.

---

## Requirements

- **3D Slicer** (Python-based scripted modules)
- Tested with Slicer versions supporting:
  - `vtkMRMLMarkups*`
  - `vtkMRMLSegmentationNode`
  - CLI module `CreateDICOMSeries`

No external Python packages are required beyond what is bundled with 3D Slicer.

---

## Installation Steps

### 1. Obtain the PLATiN modules

Clone or download the repository containing the following files:

- `SEEG_LiTT_Planner.py`
- `TrajectoryFromPoints.py`
- `TrajectoryFusion.py`
- `PLATiN_Launcher.py`

---

### 2. Place files in a Slicer module directory

All files must be placed **in the same folder**.

Example:
/YourModulesFolder/PLATiN/
├── SEEG_LiTT_Planner.py
├── TrajectoryFromPoints.py
├── TrajectoryFusion.py
└── PLATiN_Launcher.py

> ⚠️ `SEEG_LiTT_Planner.py` dynamically imports `TrajectoryFromPoints.py` from the same directory.  
> The files **must not be separated**.

---

### 3. Add the folder to 3D Slicer

In 3D Slicer:

1. Open **Edit → Application Settings**
2. Go to **Modules**
3. Add the PLATiN folder to **Additional module paths**
4. Restart 3D Slicer

---

## Verifying Installation

After restarting Slicer:

1. Open the **Module Selector**
2. Look for category **PLATiN**
3. You should see:
   - **SEEG/LiTT Planner**
   - **Trajectory Fusion**

If the modules do not appear:
- verify that all `.py` files are in the same directory
- check the Python console for import errors

---

## Known Installation Constraints

- The modules assume a **working Slicer Python environment**
- DICOM export relies on the availability of the **CreateDICOMSeries** CLI module
- Output directories must be writable by the operating system

---

## Updating the Modules

To update:
1. Replace the `.py` files with newer versions
2. Restart 3D Slicer

No additional configuration is required.
