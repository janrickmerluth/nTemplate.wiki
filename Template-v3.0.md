## 01. Import + Meshing

**Description:** Imports the design spaces from a CAD body and creates a fe mesh with the specified edge length

**Basic Parameters:**

* *`Filepath`* `DesignSpace`.`Path`:

    file path to the design space. CAD guide in progress

* *`Scalar`* `MeshSize`:

    controls the edge length of the fe mesh

**Advanced Parameters:**

* *`Scalar`* `Feature angle`: 

    adjust if design space contains shallow angles that need to be resolved accuratly (e.g. near boundaries)

## 02. Face Selections

**Description:** Selects colored faces for usages as FE-Boundaries

**Basic Parameters:**

none

**Advanced Parameters:**

none

## 03. Restraints


**Description:** Restrains selected faces for all loadcases. `Restraint 1` may be duplicated if multiple restraints are needed. All Restraints have to be present in all loadcases! (see 04. Loadcases)

**Basic Parameters:**

* *`CAD Face List`* `Restraint 1`.`CAD faces`:

    Color selection of cad faces to be restrained

**Advanced Parameters:**

* *`Scalar`* `Restraint 1`.`Ux`/`Uy`/`Uz`/`Rx`/`Ry`/`Rz`: 

    set to empty if selected direction/orientation should be kept unconstrained. Unconstrained directions should be restrained by another restrained to ensure static determinedness.

## 04. Loadcases

## 05. Objectives & Constraints

## 06. Topopt

## 07. Smoothing

## 08. Boundaries

## 09. Validation Meshing

## 10. Validation Simulations

## 11. Export