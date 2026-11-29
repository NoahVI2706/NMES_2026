# Q4.5 — Ground/Air Surface Boundary Comparison

## Purpose

Compare the steady-state conductor and soil temperature fields for a convective ground/air boundary and a prescribed surface temperature equal to ambient. Both configurations use the coupled MQS–thermal model.

## Model files

- `cable_thermal.geo`, `cable_thermal.pro`, `thermal_formulation.pro`, `Jacobian_Integration.pro`: geometry, material settings, coupled PDE and output rules.
- `run_comparison.py`: meshes once, solves both surface boundary conditions and writes `results.csv` plus case-specific data in `res/`.
- `plot_results.py`: generates `temperature_comparison.png` and `surface_temperature.png`.
- `results.csv`: supplied reference comparison; overwritten by the driver.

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
py .\run_comparison.py
py .\plot_results.py
```

Use `python` if `py` does not work.

The Python driver uses the two environment variables, generates the mesh and invokes GetDP for both cases. It uses `D=30 m`, `W=60 m`, `L=1 m`, `lc_cable=0.4 mm`, `Freq=50 Hz`, `I_rms=385 A`, and `sigma_Soil_mqs=0.5 S/m`. Both cases set `bottom_bc=1` (zero flux). `surface_bc=0` denotes convection; `surface_bc=1` fixes the surface temperature to ambient.

## Reference comparison


| Surface boundary              | Surface maximum | Conductor maximum |   Input power |
| ------------------------------- | ----------------: | ------------------: | --------------: |
| Convection                    |   20.034096 °C |     59.226696 °C | 53.374274 W/m |
| Ambient-temperature Dirichlet |   20.000000 °C |     59.209667 °C | 53.374274 W/m |

The generated `results.csv` also contains DoF counts, temperature extrema and available output-power data. For the Dirichlet case, convective output power is not an applicable full-boundary heat-flow measure.
