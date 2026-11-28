# Armour-thickness study — Q3.11

## Purpose

This model investigates whether reducing the **equivalent steel-armour thickness** lowers induced electromagnetic losses in the three-core cable. It is based on the [magnetoquasistatic base model](../Base_Model/README.md), with a configurable armour thickness of **4, 3, or 2 mm**. The three-core geometry, metallic material properties, operating current, frequency and bonding configuration otherwise remain unchanged.

The study is **electromagnetic**: reduced mechanical strength, tensile capacity and protection against external damage are potential trade-offs, but are not assessed by this model.

## Source files


| File                             | Role                                                                                                                                                                   |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `cable_magnetic.geo`             | Cable cross-section, physical tags and mesh parameters, including the ONELAB control`t_armour`. Dimensions are given in **mm** and meshed geometry is scaled to **m**. |
| `cable_magnetic.pro`             | Excitation, electrical/magnetic material properties, boundary conditions and bonding assumptions.                                                                      |
| `magnetodynamic_formulation.pro` | Magnetic finite-element formulation, resolution and field/loss post-processing.                                                                                        |
| `Jacobian_Integration.pro`       | Shared Jacobian and numerical integration definitions.                                                                                                                 |

**Geometry change:** `r_armour_in = r_fill = 45 mm` remains fixed, while `r_armour_out = r_armour_in + t_armour` becomes 49, 48 or 47 mm. The external cable radius (`r_outer = 62 mm`) and soil truncation radius (`r_soil = 620 mm`) remain fixed. Only the equivalent steel annulus is reduced; this is not an individual armour-wire structural model.

## Reference settings

- `t_armour = 4` mm by default; Q3.11 compares **4, 3, 2 mm**.
- Balanced three-phase currents: **385 A RMS/phase**, `Freq = 50 Hz`.
- `Flag_Conductor = 1`: stranded/uniform-current-density phase conductors.
- `Flag_Bonding = 1`: solid-bonded lead sheaths and armour.
- `Flag_BC = 0`: Dirichlet condition at the outer soil boundary.
- `Flag_Degree_a = 1`, `s_mesh = 1`, `mur_Steel = 4`.

See the `.geo` and `.pro` files for the complete parameter list. Use the **same settings for all thicknesses** except `t_armour`, so the comparison isolates armour thickness.

## Reproduce the three configurations

Run PowerShell **from this folder**. First define `$gmsh` and `$getdp` as executable paths, as explained in the project-root README:

```powershell
$gmsh = 'C:\path\to\gmsh.exe'
$getdp = 'C:\path\to\getdp.exe'
```

For the **4 mm baseline**, generate the mesh and solve:

```powershell
& $gmsh .\cable_magnetic.geo -setnumber t_armour 4 -2 -format msh2 -o .\cable_magnetic.msh
& $getdp .\cable_magnetic.pro -solve Magnetodynamics
```

For **3 mm**, regenerate the geometry-dependent mesh before solving:

```powershell
& $gmsh .\cable_magnetic.geo -setnumber t_armour 3 -2 -format msh2 -o .\cable_magnetic.msh
& $getdp .\cable_magnetic.pro -solve Magnetodynamics
```

Repeat with `t_armour 2` for **2 mm**. The `-setnumber` option overrides the ONELAB geometry parameter without editing the source file. In this model the thickness enters the `.geo` geometry; **the mesh must be regenerated for each thickness**. The main `.pro` file discovers the `cable_magnetic.msh` file of the same basename.

**Important:** Every run writes to the same `res/` filenames. Before starting the next thickness, copy the relevant results to clearly named case folders, for example `results_by_thickness/4mm/`, `3mm/`, and `2mm/`. These folders are optional archival copies; GetDP itself always writes to `res/`.


| Quantity                     |       4 mm |       3 mm |       2 mm |
| ------------------------------ | -----------: | -----------: | -----------: |
| Aluminium losses (kW/km)     |     45.837 |     45.837 |     45.837 |
| Armour losses (kW/km)        |      2.022 |      1.536 |      1.033 |
| Lead-sheath losses (kW/km)   |      1.262 |      1.231 |      1.191 |
| Total losses (kW/km)         | **49.122** | **48.604** | **48.061** |
| Total-loss reduction vs 4 mm |         — |      1.05% |      2.16% |
| Steel-area reduction vs 4 mm |         — |      25.8% |      51.1% |

## Outputs

The GetDP post-processing writes these files in `res/`:


| Outputs                                                                                                  | Meaning                                                   |
| ---------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| `loss_Al_Wpm.dat`, `loss_Lead_Wpm.dat`, `loss_Armour_Wpm.dat`, `loss_Soil_Wpm.dat`, `loss_Total_Wpm.dat` | Integrated losses by region and in total, W/m.            |
| `B_norm.pos`, `az.pos`                                                                                   | Magnetic flux-density magnitude and vector-potential map. |
| `J_norm.pos`, `Jz_complex.pos`, `loss_density.pos`                                                       | Current-density and local loss maps.                      |
| `I_Lead_A.dat`, `I_Lead_B.dat`, `I_Lead_C.dat`, `I_Armour.dat`                                           | Complex sheath and armour currents.                       |
| `R_phaseA_ohm_per_km.dat`, `L_phaseA_mH_per_km.dat`                                                      | Phase-A impedance-related quantities.                     |

## Related models

- [Base_Model](../Base_Model/README.md): reference magnetoquasistatic formulation and parameter studies, Q3.1–Q3.3 and Q3.5–Q3.10.
- [Simplified_model](../Simplified_model/README.md): removal of unnecessary nonconducting interfaces, Q3.4.
- [Section 3 overview](../README.md): progression and question-to-model index.
