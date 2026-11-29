# Q4.2 — Thermal Computational Domain and Boundary Conditions

## Purpose

Calculate the steady-state temperature field around the buried three-core cable. The model uses a distributed, mesh-normalised thermal source with total power approximately **53.2927608 W/m**, prescribed ambient temperature and surface convection. The reference configuration imposes ambient temperature at the bottom.

## Model files

- `cable_thermal.geo`: cable and seabed geometry, physical regions and mesh.
- `cable_thermal.pro`: model parameters and thermal formulation inclusion.
- `thermal_formulation.pro`: conductivity, heat source, thermal PDE, boundary conditions and exports.
- `Jacobian_Integration.pro`: Jacobians and integration rules.
- `plot_T.py`: plot full-domain and cable temperature fields from `res/T_domain.pos`.
- `T_domain.png`, `T_cable.png`: supplied reference plots.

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
& $getdp .\cable_thermal.pro -setnumber bottom 0 -solve Thermal -pos ThermalOutputs
py .\plot_T.py
```

Use `python` if `py` does not work.Use `python`if `py`does not work.

The mesh, solution and post-processing should produce `res/T_domain.pos`,`res/T_cable.pos`, plus `T_domain.png` and `T_cable.png`. To impose a zero-heat-flux condition at the bottom boundary, change `-setnumber bottom 0` to `-setnumber bottom 1`. Review `cable_thermal.pro` and `thermal_formulation.pro` for remaining boundary and material settings.
