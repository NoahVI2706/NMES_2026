# Graded-Insulation Electrodynamic Model

## Purpose and model progression

This model implements the design improvement investigated in **Q2.8**. It builds on the [Ideal-Screens Model](../Ideal_screens/README.md): one screened phase is retained, and the semiconducting screens are treated as ideal equipotential electrodes. The original 8 mm XLPE insulation is replaced by **two concentric dielectric layers** without changing the total insulation thickness or cable diameter.

- Inner layer: from **10.25 mm to 14.25 mm**, relative permittivity **3.5**.
- Outer layer: from **14.25 mm to 18.25 mm**, relative permittivity **2.5**.
- Inner boundary: phase-A peak voltage; outer boundary: grounded.

The intention is to reduce the peak electric field near the conductor screen by redistributing the electric stress. This is a numerical concept study; it does not establish material availability, manufactureability, or long-term insulation reliability.

## Source files


| File                            | Role                                                                                                                                                                                                                   |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ABB_graded.geo`                | Builds the single-core geometry with a second insulation region and defines physical groups, electrode boundaries, and mesh size.                                                                                      |
| `ABB_graded.pro`                | Defines the two dielectric permittivities, the electrodynamic solution domain, excitation, and voltage boundary conditions.                                                                                            |
| `electrodynamic_three_core.pro` | Shared finite-element formulation,`Electrodynamics` resolution, and post-processing of potential, field, current densities, and electric energy. The inherited filename is retained to preserve the working `Include`. |
| `Jacobian_Integration.pro`      | Shared integration and Jacobian definitions needed by the formulation.                                                                                                                                                 |

The model has one phase despite the inherited formulation filename. The semiconducting layers are present geometrically but **excluded from the solution domain**, which consists of both insulation layers.

## Reproduction

Run these commands **from this folder**. Gmsh and GetDP must be installed. If they are not on your system `PATH`, first define `$gmsh` and `$getdp` as full executable paths, following the top-level project README.

```powershell
& $gmsh .\ABB_graded.geo -2 -format msh2 -o .\ABB_graded.msh
& $getdp .\ABB_graded.pro -solve Electrodynamics
```

GetDP automatically loads `ABB_graded.msh`, which shares the basename of `ABB_graded.pro`. Default conditions are 45 kV line-to-line RMS, 50 Hz and 0.25 mm maximum mesh size (as set in the source). Verify the effective settings before comparing with the saved figures.

## Generated results

The `Electrodynamics` resolution generates the following files under `res/`:


| File                 | Interpretation                                                                                                 |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `potential.pos`      | Electric scalar potential map.                                                                                 |
| `electric_field.pos` | Electric-field magnitude map for comparing graded and ungraded insulation on identical view and colour scales. |
| `j_resistive.pos`    | Resistive current-density magnitude.                                                                           |
| `j_displacement.pos` | Displacement current-density magnitude.                                                                        |
| `energy.txt`         | Stored electric energy per unit cable length, used to calculate capacitance.                                   |

## Relation to other models

- [Ideal-Screens Model](../Ideal_screens/README.md): ungraded reference, with a single homogeneous XLPE insulation region.
- [Section 2 overview](../README.md): explains the full model progression and where each question is answered.
