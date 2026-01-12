# Naming and Markups Conventions

All PLATiN modules rely exclusively on **fiducial labels** to identify entry and target points and to associate them into trajectories.

There is **no geometric pairing or automatic clustering**: if labels do not match the expected conventions, trajectories will not be generated.

---

## Markups Node Type

- Only **`vtkMRMLMarkupsFiducialNode`** nodes are used.
- Points can be located in **any** fiducial list in the scene.
- Multiple fiducial lists are allowed.

---

## Visibility Filter

Both SEEG/LiTT Planner and Trajectory Fusion can optionally:
- search **only visible** Markups nodes.

If the option *Search visible Markups only* is enabled:
- fiducials belonging to hidden Markups nodes are ignored.

---

## Entry and Target Labels

PLATiN uses a **label-based convention**:

- **Entry point** → label **without underscore**
- **Target point** → label **with underscore**

### Example

| Label | Interpretation |
|------|----------------|
| `A` | Entry |
| `A_1` | Target for entry `A` |
| `B` | Entry |
| `B_1` | Target for entry `B` |

---

## Base Key Logic

For each fiducial label:

- If the label **does not contain `_`**:
  - the entire label is treated as a **base key**
  - this point is considered the **entry**
- If the label **contains `_`**:
  - only the substring **before the first `_`** is used as base key
  - this point is considered the **target**

Example:
- Label `A_3_extra`  
  → base key = `A`

---

## Valid Trajectory Condition

A trajectory is generated **only if** both points exist:

- one **entry** with label `base`
- one **target** with label starting with `base_`

If either is missing:
- the trajectory is skipped
- no warning or error is raised

---

## Behavior in SEEG/LiTT Planner

In the **SEEG/LiTT Planner** module:

- The user explicitly types:
  - the **Entry label**
  - the **Target label**
- The module searches for:
  - a fiducial whose label matches the Entry field exactly
  - a fiducial whose label matches the Target field exactly

If one or both are not found:
- trajectory generation fails
- no output is produced

---

## Behavior in Trajectory Fusion

In **Trajectory Fusion**:

- All fiducials in the selected Markups node are scanned
- Fiducials are grouped automatically by base key
- Each valid base key produces:
  - one tube trajectory
  - one fused output volume

Output file naming:
r-{base}.nii.gz


Example:
Entry: A
Target: A_1
Output: r-A.nii.gz


---

## Multiple Targets

If multiple target points share the same base key:

Example:
- `A_1`
- `A_2`

The module:
- keeps only the **last detected target** for that base key
- previous targets are overwritten internally

No multi-target trajectory is generated.

---

## Recommendations

- Use **unique base labels** for each trajectory.
- Avoid underscores in entry labels.
- Use a consistent naming scheme across all Markups nodes.
- Ensure Markups visibility matches the intended behavior.

---

## Common Issues

| Issue | Cause |
|------|------|
| No trajectory generated | Entry or target label not found |
| Wrong pairing | Underscore in entry label |
| Missing trajectory in Fusion | Entry or target missing for a base key |

For detailed planning instructions, refer to the SEEG and LiTT planning pages.
