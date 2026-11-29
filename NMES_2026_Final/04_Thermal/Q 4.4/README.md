# Q4.4 — Coupled Magnetoquasistatic–Thermal Model

## Purpose

Solve the magnetoquasistatic and thermal equations in sequence, using time-averaged electromagnetic losses as the steady-state heat source. Locate the hottest conductor and compare its temperature with the cable's continuous-operation temperature limit.

## Model files

- `cable_thermal.geo`: cable and seabed geometry and mesh settings.
- `cable_thermal.pro`: magnetic, electrical and thermal parameters.
- `thermal_formulation.pro`: coupled MQS–thermal equations, loss sources and field exports.
- `Jacobian_Integration.pro`: integration and Jacobian definitions.
- `plot_T.py`: generates the cable-temperature plot from `res/T_cable.pos`.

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
New-Item -ItemType Directory -Force .\res | Out-Null
& $gmsh .\cable_thermal.geo -2 -format msh2 -o .\cable_thermal.msh
& $getdp .\cable_thermal.pro -setnumber sigma_Soil_mqs 0.01 -setnumber bottom_bc 0 -solve Coupled -pos ThermalOutputs
py .\plot_T.py
```

Use `python` if `py` does not work.

Reference settings: `D=30 m`, `W=60 m`, `L=1 m`, `lc_cable=0.4 mm`, `Freq=50 Hz`, phase current `385 A RMS`, solid bonding, and zero-flux bottom (`bottom_bc=0`). The solver exports regional losses, temperature tables and `res/T_cable.pos` / `res/T_domain.pos`.

## Reference numerical values


| Quantity                          |                   Reference |
| ----------------------------------- | ----------------------------: |
| Conductor losses                  |               49.011611 W/m |
| Sheath losses                     |                1.354085 W/m |
| Armour losses                     |                2.927065 W/m |
| Total losses                      |           **53.292761 W/m** |
| Maximum conductor temperature     | **59.253187 °C** (phase C) |
| Ground/air surface maximum        |               20.034043 °C |
| Degrees of freedom, MQS + thermal |             64,960 + 32,649 |

The `results.txt` file contains the more detailed reference results. New solver runs may differ slightly with mesh or software version.
