# Air-Void Electrodynamic Model

## Purpose

This model extends the [Ideal-Screens Model](../Ideal_screens/README.md) by introducing a circular air-filled cavity into the XLPE insulation of phase A. It supports **Q2.5**: comparing the electric field with and without a defect, and examining sensitivity to void size and radial position.

As in the ideal-screens model, the electric potential is solved in the dielectric domain only. The XLPE and air void are assigned distinct electrical permittivities and conductivities; the XLPE inner boundary is held at phase-A voltage and its outer boundary is grounded. In a 2D cross-section, the void represents a cavity extending uniformly along the cable axis, not a spherical void.

## Files


| File                            | Purpose                                                                                                                                |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `ABB_void.geo`                  | Creates the screened single-core geometry, subtracts a circular void from XLPE, defines physical regions/boundaries and mesh settings. |
| `ABB_void.pro`                  | Defines the XLPE + air computational domain, electrical properties, 50 Hz excitation and boundary conditions.                          |
| `electrodynamic_three_core.pro` | Reused FE weak formulation, solver and post-processing of potential, electric-field norm and stored electric energy.                   |
| `Jacobian_Integration.pro`      | Jacobian and integration definitions required by the formulation.                                                                      |
| `res/`                          | Generated results for the most recently solved void configuration.                                                                     |

## Differences from the Ideal-Screens Model

- A separate circular **AirVoid** region is introduced inside the XLPE.
- The electrical domain is `Domain_Ele = Region[{XLPE, AirVoid}]` instead of XLPE alone.
- Air-void properties are `epsilon_r = 1` and `sigma = 1e-15 S/m`; XLPE uses `epsilon_r = 2.5` and `sigma = 1e-18 S/m`.
- The phase-A voltage, grounded outer XLPE boundary and finite-element formulation are otherwise retained.

## Reference settings and parameter study

The original `ABB_void.geo` defines the following directly editable parameters (metres):

```geo
voidRadius = 0.0005;     // reference radius: 0.5 mm
voidDistance = 0.014;    // reference offset: 14 mm from the phase-A centre
Mesh.MeshSizeMax = 0.001;
```

For the Q2.5 sensitivity cases, change `voidRadius` and `voidDistance` in `ABB_void.geo`, rerun the mesh and solve, and save the outputs under distinct case names before moving to the next case.


| Case       | Radius (mm) | Radial position (mm) |
| ------------ | ------------: | ---------------------: |
| Reference  |        0.50 |                   14 |
| Position 1 |        0.50 |                   12 |
| Position 2 |        0.50 |                   16 |
| Radius 1   |        0.25 |                   14 |
| Radius 2   |        0.75 |                   14 |

The last two columns specify the void centre relative to the core centre, not the position of its edge. Preserve the same settings and colour scales when comparing field maps.

## Reproduction

Run these commands **from this model folder**, after configuring `$gmsh` and `$getdp` in PowerShell as described in the repository root README:

```powershell
& $gmsh .\ABB_void.geo -2 -format msh2 -o .\ABB_void.msh
& $getdp .\ABB_void.pro -solve Electrodynamics
```

## Generated results and limitations

The original post-processing writes:


| File                     | Meaning                                                   |
| -------------------------- | ----------------------------------------------------------- |
| `res/potential.pos`      | Complex electric scalar potential in the XLPE and cavity. |
| `res/electric_field.pos` | Electric-field magnitude in the XLPE and cavity.          |
| `res/energy.txt`         | Integrated electric energy per unit length.               |

## Related models

- [Ideal-Screens Model](../Ideal_screens/README.md): healthy single-core reference, without a cavity.
- [Graded-Insulation Model](../Graded_insulation/README.md): alternative permittivity distribution proposed for Q2.8.
