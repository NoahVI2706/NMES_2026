# Section 4b — Nonlinear Electrothermal Analysis (Q4.7–Q4.9)

## Purpose

Study the effect of temperature-dependent aluminium electrical conductivity on the three-core cable's electromagnetic losses and steady-state temperature field. The Python driver couples successive magnetoquasistatic–thermal finite-element solves to a conductivity-update step until the conductor temperatures converge. Two mesh sizes are compared to assess sensitivity to discretisation.


| Question | What is investigated?                                                                                        | Where to find it                                                                                    |
| ---------- | -------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| **Q4.7** | Iteration, convergence criterion, tolerance, number of iterations and mesh effect                            | `run_nonlinear.py`, `outputs/all_iterations.csv`, `outputs/convergence.png`                         |
| **Q4.8** | Changes in field maps, temperatures, losses and effective AC resistance                                      | Per-mesh`linear_reference/`, `nonlinear_final/` outputs and `outputs/mesh_summary.csv`              |
| **Q4.9** | Whether the constant-conductivity model underestimates conductor temperature and its implications for rating | Compare linear/nonlinear temperatures and losses in`mesh_summary.csv`; interpretation in the report |

**Scope of Q4.8:** The driver exports temperature, magnetic-flux-density and current-density maps, losses and an effective resistance calculated from *total* losses. It does **not** currently export phase inductance, and the effective resistance is **not** a conductor-only resistance. That comparison must be obtained separately if required.

## Files

- `cable_thermal.geo`: three-core cable geometry, seabed and adjustable mesh size.
- `cable_thermal.pro`: electrical, magnetic and thermal model parameters.
- `thermal_formulation.pro`: coupled finite-element formulations, loss sources and post-processing.
- `Jacobian_Integration.pro`: integration and Jacobian rules.
- `run_nonlinear.py`: mesh generation, repeated coupled solves, conductivity update, CSV records, logs and plots.

## Physical and numerical settings

- Phase currents: **385 A RMS** at **50 Hz**, with bonded sheaths and armour.
- Reference conductivity: **3.51646 × 10⁷ S/m** at **20 °C**; temperature coefficient **0.00390 K⁻¹**.
- Ambient temperature: **20 °C**. Ground surface convection: **500 W/(m² K)**.
- Thermal conductivity, W/(m·K): XLPE **0.46**; filler **0.40**; polyethylene **0.46**; seabed **1.0**.
- Thermal domain: **60 m wide × 30 m deep**, cable at **1 m** depth; fixed-temperature bottom (`bottom_bc=0`), insulated sides and convection at the top.
- Mesh sizes in the comparison: `lc_cable=1.0 mm` and `0.5 mm`; convergence tolerance **1e-6**, maximum 20 update iterations by default.

The electrical material law is

\[
\sigma(T) = \frac{\sigma_{20}}{1+\alpha(T-20\,^\circ\mathrm{C})}.
\]

The method uses **one shared effective conductivity for all three aluminium cores**, updated from the mean of their area-weighted conductor-average temperatures. It does not calculate a spatially varying elementwise conductivity. The relative convergence criterion is the maximum change in the three conductor means divided by the largest absolute conductor temperature in kelvin; see `run_nonlinear.py` for the exact expression.

## Requirements

- Gmsh and GetDP installed locally. Use their full executable paths in the commands below.
- Python **3.9+**. Matplotlib is optional for PNG plots (CSV files are written without it).
- Windows PowerShell for these copy-and-paste examples.

## How to reproduce

Open a PowerShell terminal **inside `Section 4b`**. Replace the two installation-path placeholders with the actual paths on your computer:

```powershell
$gmsh  = 'C:\\YOUR_GMSH_FOLDER\\gmsh.exe'
$getdp = 'C:\\YOUR_GETDP_FOLDER\\getdp.exe'

# First, test the 1.0 mm case
python .\\run_nonlinear.py --gmsh "$gmsh" --getdp "$getdp" --meshes 1.0

# Then generate the two-mesh comparison (1.0 and 0.5 mm)
python .\\run_nonlinear.py --gmsh "$gmsh" --getdp "$getdp" --meshes 1.0 0.5
```

If `python` is not recognised, use `py -3` or `py`. For optional plots, run `python -m pip install matplotlib`. The driver generates its own Gmsh mesh and calls the coupled GetDP solve at every iteration; **do not manually rerun GetDP between iterations**.
