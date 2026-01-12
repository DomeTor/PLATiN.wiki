# MPR Trajectory Views

The **SEEG/LiTT Planner** module can configure trajectory-aligned MPR views to visualize a planned trajectory (both for **LiTT** and **SEEG**).

This feature:
- sets the slice views (Red/Green/Yellow) to a trajectory-based orientation,
- places the slice origin at the **trajectory midpoint**,
- enables optional **in-plane rotation** of each slice view via sliders.

The implementation is in `SEEG_LiTT_Planner.py` through:
- `createTrajectoryMPR(entryLabel, targetLabel, searchOnlyVisible)`
- `rotateTrajectoryMPRInPlane(sliceName, angleDeg)`

---

## When to use it

Use **Create MPR** after you have defined:
- an **Entry** fiducial label
- a **Target** fiducial label

The module searches the fiducials by label (exact match) before configuring the slice views.

---

## Creating trajectory-based MPR

### Buttons
The module provides two buttons (same behavior, different input fields):

- **Create MPR (LiTT)**  
  Uses the LiTT Entry/Target label fields.

- **Create MPR (SEEG)**  
  Uses the SEEG Entry/Target label fields.

Both buttons call the same backend function:
createTrajectoryMPR(entryLabel, targetLabel, searchOnlyVisible)

### What happens after clicking Create MPR
1. The module finds the two fiducial points by label.
2. It computes the trajectory axis from **Entry → Target**.
3. It sets the slice views to **Reformat mode**.
4. It sets the slice origin at the **trajectory midpoint**.
5. It stores a “base” SliceToRAS matrix for each slice view (used later for rotations).
6. It enables the MPR rotation sliders and resets them to **0°**.

If slice views are not available (e.g., no layout manager), the function raises an error.

---

## Slice orientation definition

The slice orientations are defined from the trajectory direction:

### Red slice
- plane **perpendicular** to the trajectory  
  (the slice plane normal is aligned with the trajectory axis)

### Green slice
- plane **parallel** to the trajectory

### Yellow slice
- plane **parallel** to the trajectory
- and orthogonal to Green

All three views are centered at the trajectory midpoint.

### Note on Green/Yellow mirroring
The code includes a specific correction applied only to **Green** and **Yellow** to avoid left-right mirroring:
- it flips both the transverse (X) axis and the normal (Z) axis for these two views
- Red is not modified by this correction

---

## In-plane rotation controls

After Create MPR, the module enables three sliders that rotate views **within their own plane**:

- Rotate **Red** MPR in-plane (degrees)
- Rotate **Green** MPR in-plane (degrees)
- Rotate **Yellow** MPR in-plane (degrees)

### Range and meaning
- range: **0..360°**
- each slider rotates only the corresponding slice view
- rotation is performed around the slice **normal** axis (Z of SliceToRAS)
- the slice position (origin) and normal are preserved; only the in-plane X/Y axes rotate

Internally, each slider calls:
rotateTrajectoryMPRInPlane(sliceName, angleDeg)

### Important behavior
In-plane rotation works only **after** Create MPR has been executed at least once.
If no base SliceToRAS matrices were stored yet, the rotation call has no effect.

---

## Fit slice to content

After applying an in-plane rotation, the module attempts to call:
- `FitSliceToAll()`  
to keep the slice view fitted to available data (best-effort; failures are ignored).

---

## Summary

- **Create MPR** configures Red/Green/Yellow slices based on the entry→target trajectory.
- The slice origin is set at the **trajectory midpoint**.
- Three sliders allow **per-slice in-plane rotation** (0..360°).
- Green/Yellow include a specific mirror correction; Red does not.
