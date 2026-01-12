# LiTT Trajectory Planning

LiTT trajectory planning is performed using the **SEEG/LiTT Planner** module in **LiTT mode**.

The module generates a trajectory between an entry and a target point and models:
- a trajectory line,
- a fiber (tube) model,
- one or more necrosis models aligned to the trajectory.

All geometric objects are generated using **fiducial points only**.

---

## Input Requirements

### Required nodes
- At least one `vtkMRMLMarkupsFiducialNode`
- Two fiducial points:
  - **Entry**
  - **Target**

Both points must already exist in the scene before running the planner.

---

## Entry and Target Selection

### Entry label
Text field:  
**“Entry label (e.g., A)”**

- The module searches for a fiducial whose label **exactly matches** this string.
- The point is interpreted as the **entry point**.

### Target label
Text field:  
**“Target label (e.g., A_1)”**

- The module searches for a fiducial whose label **exactly matches** this string.
- The point is interpreted as the **target point**.

If either point is not found:
- trajectory generation fails
- no output nodes are created

---

## Markups Visibility Filter

### Search visible Markups only
Checkbox.

When enabled:
- only fiducial nodes whose display visibility is ON are searched.

Hidden fiducials are ignored.

---

## Trajectory Line

The trajectory is defined as the straight line connecting:
- Entry → Target

Internally:
- a `vtkMRMLMarkupsLineNode` is created
- the line direction is normalized and reused for all subsequent models

### Also show Markups line
Checkbox.

- If enabled, the trajectory line remains visible.
- If disabled, the line is hidden after generation.

---

## Fiber Model

The fiber represents the physical LiTT applicator.

### Fiber diameter (mm)
Numeric field.

- Used to generate a **tube model** along the trajectory.
- Radius = `fiberDiameter / 2`
- Minimum enforced radius > 0

### Fiber color
Color selector.

- Applied to the display node of the fiber model.

---

## Base Name

### Base name
Text field.

- Used as the base name for all generated nodes.
- If empty, a default name is generated:
Trajectory {Entry}→{Target}

Generated nodes include:
- trajectory line
- fiber model
- necrosis models

---

## Overwrite Behavior

### Overwrite output with same name
Checkbox.

When enabled:
- existing nodes with the same name are removed
- new nodes are created with the same base name

When disabled:
- existing nodes are preserved
- generation may fail or produce duplicate content depending on the scene state

---

## Actions

### Generate
Creates:
- trajectory line
- fiber model
- necrosis model(s)

Uses current UI parameters.

### Update trajectory/necrosis
Regenerates outputs **forcing overwrite**, regardless of the checkbox state.

---

## Output Summary

After successful generation, the scene contains:
- 1 Markups Line node (trajectory)
- 1 Model node (fiber)
- 1 or more Model nodes (necrosis)

All outputs are aligned along the entry→target axis.

---

## Notes

- No collision checking or anatomical constraints are applied.
- No image-based optimization is performed.
- Geometry is purely point-driven.

For details on necrosis generation, see **LiTT Necrosis Model**.
