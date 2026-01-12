# Trajectory Fusion

**Trajectory Fusion** is a PLATiN module that converts planned trajectories into voxel-based volumes and fuses them into a reference image.

The module:
- reads entry and target points from a Markups Fiducial list,
- automatically pairs them based on label naming conventions,
- generates tube models representing trajectories,
- converts them into segmentations,
- fuses them into a reference volume,
- exports the result as NIfTI files,
- optionally reorients volumes to RAS and exports them as DICOM series.

The module does not modify the original reference volume.

---

## Input Requirements

### Required nodes

- One `vtkMRMLMarkupsFiducialNode`
- One `vtkMRMLScalarVolumeNode` (reference volume)

Both must already exist in the scene before running the module.

---

## Markups Selection

### Markups selector
Node selector for a **Markups Fiducial** list.

- All fiducials in the selected node are scanned.
- Entry and target points are paired automatically based on their labels.
- The module does not require manual specification of entry/target labels.

Label interpretation is described in detail in **Naming and Markups Conventions**.

---

## Reference Volume

### Reference volume selector
Node selector for a scalar volume (typically T1-weighted MRI).

The reference volume provides:
- geometry (spacing, origin, orientation),
- voxel grid used for fusion.

---

## Trajectory Construction

For each valid entry–target pair:

1. A straight line is defined between the two points.
2. A tube model is generated along the line.
3. The tube is converted into a segmentation.
4. The segmentation is converted into a labelmap aligned to the reference volume.

Only pairs with **both entry and target present** produce a trajectory.

---

## Intensity Value

### Intensity slider
Numeric slider.

- Controls the voxel intensity assigned to trajectory voxels.
- The generated labelmap is multiplied by this value and **added** to a copy of the reference volume array:
fusedArray = referenceArray + labelArray * intensity

This allows trajectories to be clearly visible in the fused volume.

---

## Output Directory

### Output directory selector
Button used to select a writable folder.

All generated files are saved inside this directory.

If the directory is not set or not writable:
- generation fails
- no output files are produced

---

## Output Naming

For each trajectory base key `{base}`, the module generates:

r-{base}.nii.gz

Example:
Entry: A
Target: A_1
Output: r-A.nii.gz

Each output volume contains:
- the original reference volume
- the fused trajectory voxels

---

## Generate Trajectories

### Generate Trajectories button

When clicked, the module:
1. Scans the selected Markups node
2. Groups fiducials by base key
3. Generates trajectories for all valid pairs
4. Saves one NIfTI file per trajectory

The process is fully automatic and batch-oriented.

---

## Optional RAS and DICOM Export

Trajectory Fusion provides two additional export mechanisms:

1. **Automatic RAS + DICOM export during generation**
2. **Manual RAS + DICOM export from existing NIfTI files**

These features are described in detail in:
- **Fused NIfTI Generation**
- **DICOM and RAS Export**

---

## Notes and Limitations

- Trajectories are always straight lines.
- No collision checking or anatomical constraints are applied.
- If multiple targets share the same base key, only the last one is used.
- Existing output files with the same name may be overwritten.
- Errors in one trajectory do not necessarily stop the processing of others.

For details on export options, see **DICOM and RAS Export**.