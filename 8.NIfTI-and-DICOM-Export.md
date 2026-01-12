# Fused NIfTI and DICOM Export

This page describes how **Trajectory Fusion** generates fused volumes and exports them in **NIfTI** and **DICOM** formats.

All operations are implemented in `TrajectoryFusion.py` and are performed without modifying the original reference volume.

---

## Overview of the Export Pipeline

For each valid trajectory, the module performs the following steps:

1. Generate a tube model between entry and target points
2. Convert the tube model into a segmentation
3. Convert the segmentation into a labelmap aligned to the reference volume
4. Fuse the labelmap into a copy of the reference volume
5. Save the result as a **NIfTI file**
6. *(Optional)* Reorient the NIfTI to RAS
7. *(Optional)* Export the RAS-oriented volume as a **DICOM series**

Each trajectory is processed independently.

---

## Fused Volume Generation (NIfTI)

### Reference Volume Role

The reference volume defines:
- voxel spacing
- image dimensions
- orientation
- origin

The generated trajectory voxels are aligned to this geometry.

---

### Intensity Value

The **Intensity** slider controls the voxel value assigned to the trajectory.

Internally:
fusedArray = referenceArray + labelArray * intensityValue

This ensures that:
- original image content is preserved
- trajectories are clearly visible

---

### Output Naming

For each trajectory base key `{base}`, the following file is saved:

r-{base}.nii.gz

Example:
Entry: A
Target: A_1
Output: r-A.nii.gz

All NIfTI files are written to the selected output directory.

---

## Automatic RAS and DICOM Export

### Enabling automatic export

Enable the checkbox:

**“Reorient in RAS + Export NIfTI to DICOM”**

When enabled, for each generated NIfTI file the module automatically:

1. Creates a RAS-oriented copy of the NIfTI file
2. Exports the RAS volume as a DICOM series

---

### RAS Reorientation

The RAS-oriented file is saved by:
- adding `-RAS` before the file extension

Examples:
r-A.nii.gz → r-A-RAS.nii.gz
r-B.nii → r-B-RAS.nii

If a filename already contains `-RAS`, it is not duplicated.

---

### DICOM Export

The DICOM series is written to:

{outputDirectory}/DICOM/{volumeName}/

where `{volumeName}` is the name of the RAS NIfTI file without extension.

Each trajectory produces a separate DICOM series.

---

### DICOM Metadata Fields

When automatic export is enabled, the following fields become active:

#### Patient Name
Used to populate the DICOM **Patient Name** field.

#### Modality
Used to populate DICOM tag **(0008,0060)**.  
Default value: `MR`

#### Series Description
Used to populate the DICOM **Series Description** field.

---

## Manual RAS and DICOM Export

Trajectory Fusion also allows manual export from existing NIfTI files.

### Refresh NIfTI list from output folder
Scans the selected output directory and lists:
- `.nii`
- `.nii.gz` files

---

### Manual Export Workflow

1. Select one or more NIfTI files from the list
2. Click:
   **“Reorient selected to RAS + Export selected to DICOM”**

For each selected file, the module:
1. Creates a RAS-oriented NIfTI (if not already present)
2. Exports a corresponding DICOM series

---

## Technical Notes

- RAS reorientation is always performed **before** DICOM export.
- DICOM export uses the **CreateDICOMSeries** CLI module.
- In some environments, the module executes the CLI via a direct executable call to ensure compatibility.
- Errors during RAS conversion or DICOM export are reported per file and do not necessarily stop processing of other files.

---

## Limitations

- Only straight trajectories are supported.
- No anatomical validation is performed.
- Existing output files may be overwritten.
- DICOM export requires a functional CreateDICOMSeries CLI module in 3D Slicer.

For trajectory generation details, see **Trajectory Fusion**.