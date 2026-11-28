# Q4.6 — Thermal Model Validation Parameters

## Purpose

Run the coupled MQS–thermal calculation using the adjusted electrical and thermal material properties used in the validation comparison. The assignment also requires an analytical IEC-style conductor-temperature estimate and an interpretation of differences; **that analytical calculation is not generated automatically by this solver folder**.

## Model files

- `cable_thermal.geo`: cable and seabed geometry.
- `cable_thermal.pro`: coupled-model parameter definitions.
- `thermal_formulation.pro`: coupled MQS–thermal equations, losses and field exports.
- `Jacobian_Integration.pro`: integration and Jacobian definitions.
- `results.txt`: supplied numerical reference summary.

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
& $gmsh .\cable_thermal.geo -2 -format msh2 -o .\cable_thermal.msh -v 1
& $getdp .\cable_thermal.pro -setnumber sigma_conductor 2.4425e7 -setnumber kappa_xlpe 0.2857 -setnumber kappa_filler 0.1667 -setnumber kappa_polyethylene 0.2857 -setnumber sigma_Soil_mqs 0.01 -setnumber bottom_bc 1 -solve Coupled -pos ThermalOutputs -v 5
```

The effective conductor conductivity is prescribed as `2.4425e7 S/m` and the thermal conductivities are set to the values shown above. The remaining defaults are in the `.pro` files. The reported reference output is approximately **74.924510 W/m** total losses and **87.666084 °C** maximum conductor temperature; compare the generated values with `results.txt`.
