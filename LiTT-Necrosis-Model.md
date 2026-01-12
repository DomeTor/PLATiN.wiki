# LiTT Necrosis Model

In LiTT mode, PLATiN can generate one or multiple **necrosis models** aligned to the planned trajectory.

Necrosis is represented as a **3D ellipsoid** (vtkParametricEllipsoid) that is:
- positioned along the entry→target axis,
- oriented to follow the trajectory direction,
- converted to a surface model (`vtkMRMLModelNode`).

The necrosis generation is implemented in `TrajectoryFromPoints.py` and is invoked by the **SEEG/LiTT Planner** module.

---

## Geometry Definition

### Trajectory axis
The trajectory is the vector from:
- **Entry point** → **Target point**

A normalized direction vector is computed and used to:
- orient the necrosis ellipsoid,
- place its center along the axis.

---

## Necrosis Size Parameters

Necrosis size is controlled by two UI fields:

### Necrosis diameter (mm)
Defines the **minor radius** of the ellipsoid:

- `r_minor = necrosisDiameter / 2`

This applies to the two axes orthogonal to the trajectory.

### Necrosis length (mm)
Defines the **major radius** (along the trajectory axis):

- `r_major = necrosisLength / 2`

This axis is aligned with the entry→target direction.

---

## Single vs Multiple Necrosis Generation

The planner supports two mutually exclusive modes:

1. **Single necrosis**
2. **Multiple necrosis (offset list)**

Which mode is used depends on the content of the UI field **Multiple offsets (mm)**.

---

## Single Necrosis Mode

### Trigger condition
Used when:
- **Multiple offsets (mm)** is empty

### UI parameter used
- **Necrosis start from A_1 (mm)**

This value is interpreted as an **offset from the target point** along the trajectory axis.

---

## Multiple Necrosis Mode

### Trigger condition
Used when:
- **Multiple offsets (mm)** contains one or more values

### Parsing rules for Multiple offsets
The offsets string is parsed as follows:
- `;` is treated as `,`
- the string is split by `,`
- each token is stripped and converted to float
- if parsing produces no numeric values, it defaults to `[0.0]`

Example accepted inputs:
- `0, 5, 12.5`
- `0; 5; 12.5`
- ` 0 , 5 , 12.5 `

### Meaning of each offset
Each value is interpreted as:
- **distance from the target point** (in mm)

One necrosis model is generated for each offset in the list.

---

## Necrosis Center Placement (Important)

For each offset (single or multiple), the center of the ellipsoid is placed starting from the **target** and moving backward along the axis.

The implemented logic is:

1. Clamp offset to non-negative:
   - `offsetFromTarget = max(0.0, offsetFromTargetMm)`

2. Add an additional shift equal to the major radius:
   - `offset = offsetFromTarget + r_major`

3. Compute the center:
   - `center = targetPoint - axis * offset`

This means the ellipsoid is not centered exactly at the requested offset,
but **shifted by half its length** (`r_major`) so that the ellipsoid extends along the axis consistently.

---

## Orientation

The ellipsoid is oriented so that its **major axis** follows the trajectory direction.

Internally:
- a transformation matrix is created,
- the ellipsoid is transformed so its long axis aligns with the entry→target vector,
- the transformed ellipsoid is converted into a surface model.

---

## Output Nodes and Naming

### Model node creation
Each necrosis is output as a `vtkMRMLModelNode`.

### Naming convention (multiple necrosis)
When multiple offsets are used, models are named like:

- `"{trajectoryName} (necrosi 1)"`
- `"{trajectoryName} (necrosi 2)"`
- ...

The counter starts at 1 and follows the order of the parsed offsets.

### Color
The **Necrosis color** UI selector controls the model display color of each necrosis model.

---

## Notes and Limitations

- Necrosis is purely geometric (ellipsoid); no image-based tissue simulation is performed.
- Offsets are interpreted relative to the **target point**.
- Negative offsets are clamped to 0 before placement.
- Each necrosis model is an independent surface model node.

For trajectory and fiber generation details, see **LiTT Trajectory Planning**.
