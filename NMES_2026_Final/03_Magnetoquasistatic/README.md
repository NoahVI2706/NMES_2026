# Section 3 — Magnetoquasistatic Analysis

This section calculates the magnetic field, induced currents, Joule losses, phase resistance and inductance of the **three-core 45/52 kV ABB submarine cable** at power frequency. The model includes aluminium phase conductors, individual lead sheaths, equivalent magnetic steel armour, surrounding cable materials and the truncated soil domain.

The baseline uses a **two-dimensional, time-harmonic magnetic-vector-potential formulation** with balanced **385 A RMS/phase at 50 Hz**. The default reference configuration represents stranded phase conductors, solid bonding and a Dirichlet outer boundary at 620 mm. Material and model controls are described in each model's `.pro` and README.

Each model folder is self-contained: geometry (`.geo`), main GetDP problem (`.pro`), formulation, Jacobian/integration definitions, reproduction instructions and saved `res/` outputs. The common PowerShell executable setup will be explained in the [project-root README](../README.md).

## Model progression


| Model                                          | Purpose                                                                                                                                                                                           | Questions               |
| ------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------- |
| [Base_Model](Base_Model/README.md)             | Full three-core cable and surrounding soil, with parameter switches for truncation, conductor model, bonding, magnetic boundary conditions, mesh and frequency. Primary magnetic reference model. | Q3.1–Q3.3, Q3.5–Q3.10 |
| [Simplified_model](Simplified_model/README.md) | Replace nonconducting, nonmagnetic XLPE and semiconductor interfaces with equivalent insulation regions; quantify the effect on accuracy and mesh size.                                           | Q3.4                    |
| [Armour_thickness](Armour_thickness/README.md) | Starting from the full magnetic geometry, change equivalent steel-armour thickness from 4 to 3 to 2 mm; evaluate induced losses and the electromagnetic design trade-off.                         | Q3.11                   |

**Progression:** the **Base_Model** is the common starting point, with two separate branches: **Simplified_model** (computational efficiency) and **Armour_thickness** (design variation)

## Question-to-model index


| Question                                             | Where to find the implementation and results                                                                                                                                                                |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Q3.1 — Domain, truncation and magnetic boundary** | `Base_Model/cable_magnetic.geo` (`r_soil`), `cable_magnetic.pro` (`Flag_BC`); compare Dirichlet and asymptotic outer conditions with different soil radii. The slides give the reference convergence study. |
| **Q3.2 — Stranded vs massive conductors**           | `Base_Model`, change `Flag_Conductor` between 1 and 2.                                                                                                                                                      |
| **Q3.3 — Bonding and induced currents**             | `Base_Model`, `Flag_Bonding = 1` (solid) versus `2` (single-point); sheath and armour currents in `res/I_*.dat`.                                                                                            |
| **Q3.4 — Geometrical simplification**               | `Simplified_model` versus `Base_Model`; compare triangle count, total losses and inductance.                                                                                                                |
| **Q3.5 — Mesh convergence**                         | `Base_Model`, vary `s_mesh` / individual `.geo` mesh sizes; save numerical results for each mesh.                                                                                                           |
| **Q3.6 — Magnetic field**                           | `Base_Model/res/B_norm.pos` and `az.pos`.                                                                                                                                                                   |
| **Q3.7 — Current density**                          | `Base_Model/res/J_norm.pos` and `Jz_complex.pos`.                                                                                                                                                           |
| **Q3.8 — Loss distribution**                        | `Base_Model/res/loss_density.pos` and regional loss tables.                                                                                                                                                 |
| **Q3.9 — Total losses and cable parameters**        | `Base_Model/res/loss_*.dat`, `R_phaseA_ohm_per_km.dat` and `L_phaseA_mH_per_km.dat`.                                                                                                                        |
| **Q3.10 — Frequency dependence**                    | `Base_Model`, vary `Freq` and save results from each frequency.                                                                                                                                             |
| **Q3.11 — Armour design modification**              | `Armour_thickness`, `t_armour = 4, 3, 2` mm; compare armour, sheath and total losses.                                                                                                                       |

## Reproduction workflow

Tested software: **Gmsh 4.15.2** and **GetDP 3.5.0**. In PowerShell, define the executable paths for your own machine:

```powershell
$gmsh = 'C:\path\to\gmsh.exe'
$getdp = 'C:\path\to\getdp.exe'
```

Change into the specific model folder. For **Base_Model**:

```powershell
& $gmsh .\cable_magnetic.geo -2 -format msh2 -o .\cable_magnetic.msh
& $getdp .\cable_magnetic.pro -solve Magnetodynamics
```

`Armour_thickness` uses the same filenames but exposes `t_armour` in its `.geo`; `Simplified_model` uses `cable_magnetic_simplified.geo` and `cable_magnetic_simplified.pro`. Follow the exact commands in each model's README.

The `res/` folder contains numerical `.dat` tables and Gmsh `.pos` maps. **Successive runs overwrite the same output filenames**: preserve all comparison cases in separate labelled output folders before running another case. Only changing geometry or mesh sizes requires remeshing; material/excitation/bonding variants can normally reuse the current mesh when the geometry is unchanged.

Return to the [project-root README](../README.md) for the rest of the cable project.
