# SEEG Trajectory Planning

SEEG trajectory planning is performed using the **SEEG/LiTT Planner** module in **SEEG mode**.

The module generates a straight stereotactic trajectory between an entry and a target point and models a complete SEEG electrode composed of:
- a shaft (tube),
- multiple contacts (cylindrical elements).

All geometry is derived exclusively from user-defined fiducial points.

---

## Input Requirements

### Required nodes
- At least one `vtkMRMLMarkupsFiducialNode`
- Two fiducial points:
  - **Entry**
  - **Target**

Both points must already exist in the scene before generating a SEEG trajectory.

---

## Entry and Target Selection

### Entry (SEEG)
Text field:  
**“Entry label (e.g., A)”**

- The module searches for a fiducial whose label **exactly matches** the entered text.
- The point is interpreted as the **entry point** of the electrode.

### Target (SEEG)
Text field:  
**“Target label (e.g., A_1)”**

- The module searches for a fiducial whose label **exactly matches** the entered text.
- The point is interpreted as the **target point** of the electrode.

If one or both points are not found:
- the SEEG trajectory is not generated
- no output nodes are created

---

## Saved SEEG

### Saved SEEG selector
Dropdown menu listing previously generated SEEG trajectories.

### Load
Button.

- Restores the parameters (entry, target, geometry settings) associated with the selected SEEG trajectory.
- Parameters are retrieved from the module state node.

---

## Electrode Geometry Parameters

### Number of contacts
Dropdown menu.

Allowed values:
- `5`
- `8`
- `10`
- `12`
- `15`
- `18`

This value determines how many contact cylinders are generated along the shaft.

---

### Contact length (mm)
Numeric field.

- Length of each individual contact cylinder.
- Used for spacing and suggestion calculations.

---

### Interval (gap) (mm)
Numeric field.

- Distance between two consecutive contacts.
- Does not include contact length.

---

### Shaft radius (mm)
Numeric field.

- Radius of the shaft tube model.
- Used to generate a tube along the entire entry→target trajectory.

---

### Contact radius (mm)
Numeric field.

- Radius of each contact cylinder.
- Contacts are generated coaxially with the shaft.

---

## Contact Number Suggestion

### Suggestion label
Read-only label displayed in the UI.

The module computes:
- the distance between entry and target
- the total length occupied by contacts and gaps:
totalLength = nContacts * contactLength
+ (nContacts - 1) * gapLength

The suggestion algorithm:
- iterates through the allowed contact numbers
- selects the **smallest value** whose total length is sufficient to cover the trajectory length
- displays the suggested number in the UI

The suggestion is **informative only** and does not automatically modify the selected number of contacts.

---

## Electrode Naming

### Electrode name
Text field.

If provided:
- used as the main electrode model name
- contact model name becomes:
{Electrode name} (contacts)

If empty:
- default naming is used:
{Trajectory name} (SEEG {nContacts}C)

Contacts model name becomes:
{Trajectory name} (contacts)

---

## Trajectory and Models Creation

When generating a SEEG trajectory, the module creates:

1. **Trajectory line**
   - `vtkMRMLMarkupsLineNode`
   - connects entry and target

2. **Shaft model**
   - tube model aligned with the trajectory
   - radius defined by *Shaft radius*

3. **Contacts model**
   - multiple cylindrical elements
   - positioned sequentially along the trajectory
   - generated in a best-effort manner (wrapped in exception handling)

---

## Actions

### Generate
Creates:
- trajectory line
- shaft model
- contacts model

Uses current parameters and respects the overwrite option.

---

### Update
Regenerates the SEEG trajectory and models:
- forces overwrite of existing outputs
- useful when modifying geometry parameters

---

## Trajectory-Based MPR

### Create MPR (SEEG)
Creates trajectory-aligned MPR views.

- Uses the entry→target direction
- Enables in-plane rotation controls for:
  - Red
  - Green
  - Yellow slices

See **MPR Trajectory Views** for details.

---

## Output Summary

After successful generation, the scene contains:
- 1 Markups Line node (trajectory)
- 1 Model node (shaft)
- 1 Model node (contacts)

All models are aligned with the stereotactic trajectory.

---

## Notes and Limitations

- No anatomical constraints or collision checks are performed.
- No automatic contact optimization is applied.
- Geometry is purely based on entry and target fiducials.
- Contact generation errors are silently handled to avoid stopping the workflow.

For MPR visualization details, see **MPR Trajectory Views**.
