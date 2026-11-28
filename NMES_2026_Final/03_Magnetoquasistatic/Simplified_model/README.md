# Simplified magnetoquasistatic model — Q3.4

## Purpose

This model evaluates a **geometrical simplification** of the [base three-core magnetoquasistatic model](../Base_Model/README.md). For the magnetic calculation, the two semiconducting-screen regions and XLPE around each phase conductor are replaced by **one equivalent, nonconducting, nonmagnetic insulation region** (`EquivalentInsulation`, relative permeability 1). These layers already have zero modeled current density and the same permeability in the reference model.

The aluminium conductors, lead sheaths, filler, equivalent steel armour, outer jacket and surrounding soil are retained. Their metallic dimensions, applied phase currents, material properties and bonding conditions are unchanged. The purpose is to reduce mesh complexity without materially changing the calculated losses or phase inductance.

## Source files


| File                             | Role                                                                                                                                   |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `cable_magnetic_simplified.geo`  | Simplified three-core geometry, physical regions and mesh controls; geometry in mm, exported mesh in m (`Mesh.ScalingFactor = 0.001`). |
| `cable_magnetic_simplified.pro`  | ONELAB excitation and material settings, physical-region definitions and boundary conditions.                                          |
| `magnetodynamic_formulation.pro` | Complex-frequency magnetic FEM formulation, solution and result exports, shared with the original reference formulation.               |
| `Jacobian_Integration.pro`       | Jacobian and integration definitions.                                                                                                  |

Physical surface tags **4–6** now represent the three equivalent insulation annuli; tags **7–12** are intentionally absent because the separate screen/XLPE interfaces have been removed.

## Reference configuration

- Three balanced **385 A RMS** phase currents at **50 Hz**.
- `Flag_Conductor = 1`: stranded conductors (uniform imposed current density).
- `Flag_Bonding = 1`: solid-bonded lead sheaths and armour.
- `Flag_BC = 0`: homogeneous Dirichlet condition at the outer soil boundary.
- `r_soil = 620` mm; `mur_Steel = 4`; `sigma_Al = 3.77e7` S/m at 20 °C.
- `s_mesh = 1`; first-order magnetic finite elements (`Flag_Degree_a = 1`).

## Reproduction

Open PowerShell in **this folder**. Define `$gmsh` and `$getdp` as the paths to your installed executables (see the future project-root README for common setup). Run:

```powershell
& $gmsh .\cable_magnetic_simplified.geo -2 -format msh2 -o .\cable_magnetic_simplified.msh
& $getdp .\cable_magnetic_simplified.pro -solve Magnetodynamics
```

## Numerical verification — comparison with the base model


| Quantity                                  |    Base model |  Simplified model |
| ------------------------------------------- | --------------: | ------------------: |
| Total Joule losses                        |   49.1217 W/m | **49.100177 W/m** |
| Phase-A inductance                        | 0.36203 mH/km | **0.36174 mH/km** |
| Mesh triangles (reported Q3.4 comparison) |       133,676 |            79,966 |

The simplified model reduces the reported triangle count by **40.2%**, while total losses differ by approximately **−0.044%** and phase-A inductance by approximately **−0.080%**. 

## Results

GetDP writes outputs under `res/`, including:


| Files                                                                                                    | Contents                                                     |
| ---------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| `B_norm.pos`, `az.pos`                                                                                   | Magnetic flux-density magnitude and axial vector potential.  |
| `J_norm.pos`, `Jz_complex.pos`                                                                           | Current-density magnitude and complex axial current density. |
| `loss_density.pos`                                                                                       | Local mean Joule-loss density.                               |
| `loss_Al_Wpm.dat`, `loss_Lead_Wpm.dat`, `loss_Armour_Wpm.dat`, `loss_Soil_Wpm.dat`, `loss_Total_Wpm.dat` | Integrated losses by region and in total (W/m).              |
| `L_phaseA_mH_per_km.dat`, `R_phaseA_ohm_per_km.dat`                                                      | Phase-A inductance and resistance-related output.            |
| `I_Lead_A.dat`, `I_Lead_B.dat`, `I_Lead_C.dat`, `I_Armour.dat`                                           | Complex net currents in metallic sheaths and armour.         |

Open `.pos` maps in Gmsh. `.dat` files are GetDP output tables; for scalar quantities, read the relevant numerical column (for example, the middle entry of `0 49.10017706341257 0` in `loss_Total_Wpm.dat`). Keep selected validated results beside this model for reproducibility.

## Next study

See [`Armour_thickness`](../Armour_thickness/README.md) for Q3.11, the investigation of armour thickness and magnetic losses.
