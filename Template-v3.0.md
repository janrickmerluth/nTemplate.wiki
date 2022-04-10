## 01. Import + Meshing

**Description:** Imports the design spaces from a CAD body and creates a fe mesh with the specified edge length

**Basic Parameters:**

* *`Filepath`* `DesignSpace.Path`:

    file path to the design space. CAD guide in progress

* *`Scalar`* `MeshSize`:

    controls the edge length of the fe mesh

**Advanced Parameters:**

* *`Scalar`* `Feature angle`: 

    adjust if design space contains shallow angles that need to be resolved accuratly (e.g. near boundaries)

**Content:**

| *Part* | DesignSpace |  |
| --- | --- | --- |
| *Filepath* | Path | "test.step" |
| *Bool* | Rotate Y to Z | false |
| *Enum* | Heal CAD | Basic |
| *Bool* | Check Model | true |

| *Scalar* | MeshSize |
| --- | --- |

| *FE Mesh* | FEMesh | |
| --- | --- | --- |
| *CAD Body* | CAD Body | DesignSpace.bodies[0] |
| *Scalar Field* | Edge Length | MeshSize |
| *Enum* | Geometric order | Quadratic |
| *Scalar* | Span Angle | 30 deg |
| *Scalar* | Growth rate | 2 |
| *Scalar* | Feature angle | 30 deg |

## 02. Face Selections

## 03. Restraints

## 04. Loadcases

## 05. Objectives & Constraints

## 06. Topopt

## 07. Smoothing

## 08. Boundaries

## 09. Validation Meshing

## 10. Validation Simulations

## 11. Export