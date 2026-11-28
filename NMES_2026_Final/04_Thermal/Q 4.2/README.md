# Q4.2 — Thermal Computational Domain and Boundary Conditions

## Purpose

Calculate the steady-state temperature field around the buried three-core cable. The model uses a distributed, mesh-normalised thermal source with total power approximately **53.2927608 W/m**, prescribed ambient temperature and surface convection. The reference configuration uses a zero-heat-flux condition at the bottom boundary (`bottom=1`).

## Model files

- `cable_thermal.geo`: cable and seabed geometry, physical regions and mesh.
- `cable_thermal.pro`: model parameters and thermal formulation inclusion.
- `thermal_formulation.pro`: conductivity, heat source, thermal PDE, boundary conditions and exports.
- `Jacobian_Integration.pro`: Jacobians and integration rules.
- `plot_T.py`: plot full-domain and cable temperature fields from `res/T_domain.pos`.
- `ABB_three_core.geo`, `ABB_three_core.pro`, `electrodynamic_three_core.pro`, `magnetodynamic_formulation.pro`: supplementary electromagnetic files present in the folder; not required for the thermal command below.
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
& $getdp .\cable_thermal.pro -setnumber bottom 1 -solve Thermal -pos ThermalOutputs
python .\plot_T.py
```

The mesh, solution and post-processing should produce `res/T_domain.pos`, plus `T_domain.png` and `T_cable.png`. To impose ambient temperature at the bottom instead, change `-setnumber bottom 1` to `-setnumber bottom 0`. Review `cable_thermal.pro` and `thermal_formulation.pro` for remaining boundary and material settings.
