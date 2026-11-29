# Q4.3 — Mesh and Domain Convergence

## Purpose

Study the influence of cable mesh size, seabed depth and bottom boundary condition on conductor temperature. The thermal heat source and material properties are defined in the included `.pro` files.

## Model files

- `cable_thermal.geo`, `cable_thermal.pro`, `thermal_formulation.pro`, `Jacobian_Integration.pro`: parameterised geometry and thermal model.
- `run_study.py`: runs the parameter sweeps and writes `results.csv` (14 cases).
- `plot_results.py`: creates `fig_mesh.png` and `fig_domain.png` from the CSV.
- `results.csv`: supplied reference sweep results; a new run overwrites this file.

## How to reproduce

Run the commands from the folder containing this README, using a **PowerShell terminal** (for example in VS Code). Replace the two executable-path placeholders with the actual installation locations. The variables last for the current terminal session only.

```powershell
# Replace BOTH example paths with the paths on your own computer.
$env:GMSH_EXE  = 'C:\YOUR_GMSH_FOLDER\gmsh.exe'
$env:GETDP_EXE = 'C:\YOUR_GETDP_FOLDER\getdp.exe'
$gmsh  = $env:GMSH_EXE
$getdp = $env:GETDP_EXE
```

```powershell
python .\run_study.py
python .\plot_results.py
```

Use `python` if `py` does not work.

The Python driver reads `GMSH_EXE` and `GETDP_EXE` (or finds the tools on `PATH`) and runs the Gmsh/GetDP commands automatically; there is no need to run the solvers separately.


| Study              | Cases                                                                            |
| -------------------- | ---------------------------------------------------------------------------------- |
| A — cable mesh    | `D=30 m`, `W=60 m`, `bottom_bc=0`; `lc_cable=2, 1, 0.5, 0.25 mm`                 |
| B — seabed domain | `lc_cable=0.5 mm`; `D=10, 20, 30, 60, 100 m`; `W=2D`; both `bottom_bc=0` and `1` |

`bottom_bc=0` imposes ambient temperature; `bottom_bc=1` imposes zero heat flux. The near and far mesh sizes are specified in the geometry and driver. The reference plot reports a mean extrapolated conductor-temperature limit of approximately **59.2428 °C**. Check `results.csv` for errors before plotting, since solver errors are recorded as text in the CSV.
