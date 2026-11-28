# Ideal-Screens Electrodynamic Model

## Purpose and development

This model follows the [Single-Core Model](../Single_core/README.md). It retains one screened phase, but simplifies the semiconducting screens to **ideal equipotential electrodes**. The electric potential is solved only within the XLPE insulation, with the phase-A voltage imposed on its inner boundary and 0 V on its outer boundary.

The geometry file still constructs the semiconducting screens and lead sheath to define the interfaces; these regions are **excluded from the solution domain**. Comparing this model with the finite-screen single-core model tests the second geometrical/material simplification in **Q2.2**. This ideal-screen model also supports **Q2.3** (mesh refinement), **Q2.6** (current densities in XLPE), and **Q2.7** (capacitance).

## Files

| File | Purpose |
|---|---|
| `ABB_ideal.geo` | Generates the single-core geometry and named physical regions/boundaries, including the two XLPE electrode interfaces; sets the nominal mesh size. |
| `ABB_ideal.pro` | Defines the XLPE computational domain, material properties, 45 kV RMS line-to-line / 50 Hz phase-A excitation, and Dirichlet electrode constraints. |
| `electrodynamic_three_core.pro` | Shared electric-potential FE formulation, complex-frequency resolution, and post-processing of potential, electric field, current densities, and stored electric energy. The filename is inherited from the earlier model. |
| `Jacobian_Integration.pro` | Jacobian and integration definitions used by the formulation. |

## Changes relative to `Single_core`

- Retain only `XLPE` in `Domain_Ele`; the screen material regions are not solved.
- Apply the phase-A peak potential at the **inner XLPE boundary**, and ground the **outer XLPE boundary**.
- Keep the same frequency, voltage, and XLPE electrical properties.
- Use the fine nominal mesh setting `Mesh.MeshSizeMax = 0.00025` m (0.25 mm) in `ABB_ideal.geo`.

## Reproducing the reference result

Run from this model folder after defining `$gmsh` and `$getdp` in PowerShell (see [Section 2 overview](../README.md)):

```powershell
& $gmsh .\ABB_ideal.geo -2 -format msh2 -o .\ABB_ideal.msh
& $getdp .\ABB_ideal.pro -solve Electrodynamics
```

GetDP loads `ABB_ideal.msh` automatically because it shares the basename of `ABB_ideal.pro`. The solution and post-processing are executed together by the `Electrodynamics` resolution.

The project was tested with **Gmsh 4.15.2** and **GetDP 3.5.0**; record any other versions used to reproduce it.

## Outputs and their use

The `res/` folder is generated automatically:

| Output | Use |
|---|---|
| `potential.pos` | Complex electric scalar potential map. |
| `electric_field.pos` | Electric-field magnitude map and maximum field (Q2.2–Q2.3). |
| `j_resistive.pos` | Resistive current-density magnitude in XLPE (Q2.6). |
| `j_displacement.pos` | Displacement current-density magnitude in XLPE (Q2.6). |
| `energy.txt` | Electric energy per unit cable length for capacitance calculation (Q2.7). |

For the fine-mesh reference, the saved result is `W' = 0.1627351407451647 J/m`. With the phase-to-ground **peak** voltage `V_peak = sqrt(2/3) × 45000 V`:

`C' = 2 W' / V_peak² ≈ 0.24109 µF/km`.

A Q2.3 convergence plot requires **multiple mesh sizes**; the single reference run alone does not regenerate that plot. The corresponding sweep data should be retained or documented in the Section 2 overview.

## Related models

- [Three-Core Model](../Three_core/README.md): original three-phase geometry.
- [Single-Core Model](../Single_core/README.md): one phase with finite-conductivity screens.
- [Void Model](../Void/README.md): dielectric defect study, Q2.5.
- [Graded-Insulation Model](../Graded_insulation/README.md): design modification, Q2.8.
