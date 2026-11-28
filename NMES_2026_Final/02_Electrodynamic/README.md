# Section 2 — Electrodynamic Analysis

This section investigates electric potential, insulation electric stress, resistive and displacement current densities, capacitance, the effect of an insulation void, and a proposed insulation improvement for the selected three-core 45 kV ABB submarine XLPE cable.

The models follow a progression from the original geometry to simpler representations, followed by two separate studies based on the validated simplification. **Each model is self-contained:** its `.geo` file, main `.pro` file, shared formulation, and integration definitions are stored together with a model-specific README. Its `res/` directory contains outputs from the saved run.

## Model progression


| Model                                            | Development step and purpose                                                                                                                                                                                              | Main questions         |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------ |
| [Three_core](Three_core/README.md)               | Reference geometry with three screened phases and finite-conductivity semiconducting screens.                                                                                                                             | Q2.1, Q2.2             |
| [Single_core](Single_core/README.md)             | Retain phase A only. Test whether the grounded screens allow the neighbouring phases to be omitted without changing insulation stress appreciably.                                                                        | Q2.2                   |
| [Ideal_screens](Ideal_screens/README.md)         | Retain one phase but solve only in the XLPE; replace the finite-screen regions by ideal electrode boundary conditions at the inner and outer XLPE surfaces. This is the reference for subsequent insulation calculations. | Q2.2, Q2.3, Q2.6, Q2.7 |
| [Void](Void/README.md)                           | Starting from the ideal-screen reference, introduce a circular air cavity in the XLPE. Vary void radius and radial position to examine local field enhancement.                                                           | Q2.5                   |
| [Graded_insulation](Graded_insulation/README.md) | Starting from the ideal-screen reference, replace homogeneous insulation with two concentric dielectric layers of different permittivity, retaining the same total insulation thickness.                                  | Q2.8                   |

**Sequence:** `Three_core → Single_core → Ideal_screens`; from `Ideal_screens`, branch into `Void` (defect) and `Graded_insulation` (design improvement).

The main material and voltage settings are 45 kV line-to-line RMS and 50 Hz; the phase-A excitation is imposed as a peak phasor. The model-specific READMEs document the actual values and boundaries used. The Section 2 electrostatic/electrodynamic domain differs intentionally from the full cable cross-section used in later magnetic and thermal sections.

## Where to find each requested result


| Question                                         | Source model / result                                                           | Notes                                                                                                                                                                                |
| -------------------------------------------------- | --------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Q2.1 — Domain, equation and boundary conditions | `Three_core/ABB_three_core.geo`, `ABB_three_core.pro` and its README            | Original three-phase screened geometry.                                                                                                                                              |
| Q2.2 — Geometry simplifications                 | Compare`Three_core`, `Single_core`, and `Ideal_screens`                         | Use the saved electric-field maps and the comparison figures in the slides.                                                                                                          |
| Q2.3 — Mesh refinement                          | `Ideal_screens` model; repeated runs at the mesh sizes listed in the slides     | The current archive includes the fine-mesh reference but**does not include the full mesh-sweep data or an automatic sweep script**. Preserve/add those data before final submission. |
| Q2.4 — Permissible field strength               | `Ideal_screens/res/electric_field.pos` and cited reference limits in the slides | The field limits are reference values; see the presentation for the source and screen-interface comparison.                                                                          |
| Q2.5 — Air-void defect                          | `Void` versus `Ideal_screens`                                                   | The archived`Void/res/` files correspond to one saved configuration. Other radius/position cases and radial-cut comparison data are **not yet stored here as separate datasets**.    |
| Q2.6 — Resistive and displacement currents      | `Ideal_screens/res/j_resistive.pos`, `j_displacement.pos`                       | The stored maps are for XLPE. Material-by-material comparisons also involve the defined conductivities/permittivities and analytical evaluation.                                     |
| Q2.7 — Capacitance                              | `Ideal_screens/res/energy.txt`                                                  | `W′ = 0.1627351407451647 J/m` in the saved run; `C′ = 2W′/V_peak² ≈ 0.24109 µF/km`. Compare with analytical coaxial capacitance and the ABB datasheet as in the slides.        |
| Q2.8 — Insulation improvement                   | `Graded_insulation` versus `Ideal_screens`                                      | Saved graded energy`W′ = 0.1944686615005979 J/m`, corresponding to `C′ ≈ 0.2881 µF/km`. The field-reduction comparison is presented in the slides.                               |

## How to run a model

Install Gmsh and GetDP. Tested versions for the clean rebuild are **Gmsh 4.15.2** and **GetDP 3.5.0**. The repository's top-level README will contain the shared PowerShell executable setup.

In PowerShell, define the executable paths once for the current terminal session, for example:

```powershell
$gmsh = "C:\path\to\gmsh.exe"
$getdp = "C:\path\to\getdp.exe"
```

Then **change into the desired model's folder** and run the two commands below, replacing `ABB_ideal` with the basename specified in that folder's README:

```powershell
& $gmsh .\ABB_ideal.geo -2 -format msh2 -o .\ABB_ideal.msh
& $getdp .\ABB_ideal.pro -solve Electrodynamics
```

The mesh basename must match that of the `.pro` file. GetDP automatically loads that mesh, and the `Electrodynamics` resolution performs the solve and its defined post-operations. Generated solver/intermediate files (such as `.msh`, `.pre`, `.res`) may be regenerated. Each model README describes the outputs to expect in `res/`.

## Files and naming conventions

- `ABB_*.geo`: Gmsh geometry, material regions, electrode curves, mesh sizes.
- `ABB_*.pro`: physical groups, material properties, excitation, boundary conditions, and included formulation files.
- `electrodynamic_three_core.pro`: reused GetDP weak formulation, resolution and post-processing. **Its historical filename does not imply that every model contains three cores.**
- `Jacobian_Integration.pro`: shared Jacobian and numerical-integration definitions.
- `README.md`: model-specific explanation, numerical settings, commands and results.
- `res/`: saved `.pos` maps and, when implemented, `energy.txt`; see individual READMEs.
