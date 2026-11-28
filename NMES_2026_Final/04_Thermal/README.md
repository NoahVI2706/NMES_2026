# Section 4 — Coupled Magneto-Thermal Analysis (Linear Case)

## Purpose

This section investigates the temperature distribution of a buried three-core power cable using steady-state heat conduction with constant material properties. In the coupled calculations, time-averaged electromagnetic Joule losses supply the thermal heat source. The case folders are organised by assignment question; each includes its own reproduction instructions.

| Question | Investigation | Files |
|---|---|---|
| **Q4.1** | Equations and conversion of complex magnetoquasistatic fields into a real, time-averaged heat source | Implemented in the coupled formulations; explanation belongs in the written report |
| **Q4.2** | Thermal domain, material regions, boundary conditions and cooling | [Q 4.2](Q%204.2/README.md) |
| **Q4.3** | Mesh refinement, domain-size convergence and bottom-boundary sensitivity | [Q 4.3](Q%204.3/README.md) |
| **Q4.4** | Coupled field solution, conductor hotspot and operating temperature | [Q 4.4](Q%204.4/README.md) |
| **Q4.5** | Ground/air surface temperature and convection versus prescribed ambient temperature | [Q 4.5](Q%204.5/README.md) |
| **Q4.6** | Validation against the analytical rating estimate; modified thermal/electrical parameters used for the comparison | [Q 4.6](Q%204.6/README.md) |

**Q4.1** is a theoretical question, so no separate solver folder is needed. **Q4.6:** the folder provides the parameter-adjusted coupled FEM calculation; the analytical IEC-style comparison and interpretation must be presented in the accompanying report, rather than assumed to be calculated by these scripts.

## Requirements

- Gmsh (geometry and meshing; files prepared with **4.15.2**)
- GetDP (finite-element solves; source workflow used a **4.0.0 development build**; **3.5.0** may be used with numerical verification)
- Python 3 (for plotting and automated studies); NumPy and Matplotlib for plots
- Windows PowerShell for the copy-and-paste commands shown here. Linux/macOS users may adapt the shell syntax.

Install plotting dependencies if necessary:

```powershell
python -m pip install numpy matplotlib
```

## Configure executable paths

```powershell
# Replace BOTH example paths with the paths on your own computer.
$env:GMSH_EXE  = 'C:\YOUR_GMSH_FOLDER\gmsh.exe'
$env:GETDP_EXE = 'C:\YOUR_GETDP_FOLDER\getdp.exe'
$gmsh  = $env:GMSH_EXE
$getdp = $env:GETDP_EXE
```


These placeholders are **examples**, not literal directories. Replace them before running anything. You can check your configuration using `Test-Path $gmsh` and `Test-Path $getdp` (both should return `True`). If Python is unavailable as `python`, try `py -3`.

For Q4.3 and Q4.5, the Python drivers read the same `GMSH_EXE` and `GETDP_EXE` environment variables. If you already have both programs on your system `PATH`, defining the variables is optional.

## Reproduction order

1. Run the [Q4.2 thermal model](Q%204.2/README.md) and generate its plots.
2. Run the [Q4.3 convergence study](Q%204.3/README.md) if the complete sweep is required. The supplied `results.csv` records the reference study and will be overwritten by a new run.
3. Run the [Q4.4 coupled model](Q%204.4/README.md) and verify maximum temperature and power loss.
4. Run the [Q4.5 surface-condition comparison](Q%204.5/README.md). This overwrites `results.csv` in that question folder.
5. Run the [Q4.6 adjusted-parameter calculation](Q%204.6/README.md) and use it in the report's analytical validation discussion.

**Run commands inside each question's own folder.** This lets GetDP load `cable_thermal.msh` automatically for `cable_thermal.pro`. Each question has its own `res/` outputs; repeated runs may overwrite generated files. Reference data supplied in `results.csv`, `results.txt`, and PNG images are retained for comparison.

## Relationship to nonlinear analysis

The separate [Section 4b](../Section%204b/README.md) studies the effect of temperature-dependent electrical conductivity (Q4.7–Q4.9). Its iteration driver and outputs are independent of the individual linear-study folders here.
