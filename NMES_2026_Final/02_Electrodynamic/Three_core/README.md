# Three-Core Electrodynamic Model

## Purpose

This model represents the original three-core geometry for the electrodynamic analysis (Section 2).

Each phase consists of an aluminium conductor, inner semiconducting screen, XLPE insulation, outer semiconducting screen and lead sheath.

The electric-field calculation is restricted to the screens and insulation. The conductor surfaces are excited at their respective phase voltages, while the outer-screen/lead interfaces are grounded.

**Relevant questions:** Q2.1 and Q2.2.

The model serves as the reference for evaluating the single-core simplification in `../Single_core/`.

## Files


| File                             | Description                                                                         |
| ---------------------------------- | ------------------------------------------------------------------------------------- |
| `ABB_three_core.geo`             | Three-core geometry, material regions, physical boundaries and mesh settings        |
| `ABB_three_core.pro`             | Material properties, 50 Hz three-phase excitation and Dirichlet boundary conditions |
| `electrodynamic_three_core.pro` | Finite-element formulation, solver and potential/electric-field post-processing     |
| `Jacobian_Integration.pro`       | Jacobian definitions and numerical integration rules                                |

## Model settings

* Line-to-line voltage: 45 kV RMS
* Frequency: 50 Hz
* Phase angles: 0°, −120°, +120°
* All outer-screen/lead interfaces: 0 V
* First-order nodal elements
* Maximum target mesh size: 1 mm

## Reproduction


Run from this model folder after defining `$gmsh` and `$getdp` in PowerShell (see [Section 2 overview](../README.md)):

```powershell
& $gmsh .\ABB_three_core.geo -2 -format msh2 -o .\ABB_three_core.msh
& $getdp .\ABB_three_core.pro -solve Electrodynamics
```


GetDP automatically loads the `.msh` file sharing the same basename as the `.pro` file. The commands must be executed from the corresponding model folder. The variables `$gmsh` and `$getdp` must be defined before running the commands, as described in the Section 2 README.

## Results

The GetDP resolution exports:

* `res/potential.pos` — complex electric scalar potential
* `res/electric_field.pos` — electric-field magnitude

These files can be visualised in Gmsh.

## Next model

The [Single-Core Model](../Single_core/README.md) retains one screened phase to test whether the other cores can be removed without significantly affecting the electric-field distribution in the insulation.
