# Single-Core Electrodynamic Model

## Purpose

This model is derived from the [Three-Core Model](../Three_core/README.md) by removing phases B and C while retaining phase A.

The simplification is investigated in Q2.2 and provides the basis for the mesh-refinement study in Q2.3.

Because each core is enclosed by a grounded conducting screen, neighbouring phases have negligible influence on the electric field inside the retained core.

The geometry, material properties, excitation and governing equations of phase A remain unchanged.

## Files


| File                            | Description                                                                |
| --------------------------------- | ---------------------------------------------------------------------------- |
| `ABB_single.geo`                | Geometry and physical groups of one screened core, including mesh settings |
| `ABB_single.pro`                | Electrical material properties, 50 Hz excitation and boundary conditions   |
| `electrodynamic_three_core.pro` | Finite-element formulation, solver and electric-field post-processing      |
| `Jacobian_Integration.pro`      | Jacobian definitions and numerical integration rules                       |

## Changes from the Three-Core Model

* Only phase A is retained.
* Phase B and C geometries and their boundary conditions are removed.
* The electric-field formulation and material properties remain unchanged.
* The computational domain is reduced, lowering the number of mesh elements and degrees of freedom.

## Reproduction

Run from this model folder after defining `$gmsh` and `$getdp` in PowerShell (see [Section 2 overview](../README.md)):

```powershell
& $gmsh .\ABB_single.geo -2 -format msh2 -o .\ABB_single.msh
& $getdp .\ABB_single.pro -solve Electrodynamics
```

GetDP automatically loads the `.msh` file sharing the same basename as the `.pro` file. The commands must be executed from the corresponding model folder. The variables `$gmsh` and `$getdp` must be defined before running the commands, as described in the Section 2 README.

## Results

The model exports:

* `res/potential.pos`: electric scalar potential
* `res/electric_field.pos`: electric-field magnitude

For Q2.2, compare the phase-A electric field obtained here with the corresponding field in the three-core model.

The Q2.3 mesh-refinement results are documented separately in the Section 2 results.

## Next Model

The [Ideal-Screens Model](../Ideal_screens/README.md) further simplifies the single-core geometry by approximating the semiconducting screens as ideal equipotential electrodes.
