# Electromagnetic and Thermal Analysis of a Three-Core Submarine Cable

The models use **Gmsh** for geometry and meshing and **GetDP** for the finite-element formulations and solutions. Study scripts and figures use **Python**. The primary manufacturer reference is the ABB *XLPE Submarine Cable Systems* brochure, document **2GM 5007** (see [`references/README.md`](references/README.md)).

## Repository guide


| Folder                                                      | Content                                                                                                  | Assignment questions  |
| ------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ----------------------- |
| [`02_Electrodynamic/`](02_Electrodynamic/README.md)         | Three-core and simplified electric models; ideal screens; insulation void; graded dielectric             | Q2.1–Q2.8            |
| [`03_Magnetoquasistatic/`](03_Magnetoquasistatic/README.md) | Three-phase magnetic reference, geometry simplification, and armour-thickness study                      | Q3.1–Q3.11           |
| [`04_Thermal/`](04_Thermal/README.md)                       | Linear heat conduction, convergence, coupled losses/temperature, surface boundary conditions, validation | Q4.1–Q4.6            |
| [`04b_Nonlinear/`](04b_Nonlinear/README.md)                 | Iteratively coupled electrothermal calculations with temperature-dependent aluminium conductivity        | Q4.7–Q4.             |
|                                                             |                                                                                                          | Q1 and validation     |
| [`AI_USAGE.md`](AI_USAGE.md)                                | Disclosure of AI-assisted work, scope and verification responsibilities                                  | Project documentation |

**Section 1** (cable selection, properties, assumptions and excitation) is documented in the presentation/appendix and in the model parameters, rather than in a separate code folder.

Each model or question folder has a dedicated `README.md` describing its purpose, relevant source files, exact solve commands, parameter settings and output files. **Start with that README when reproducing a particular result**. The workflows are organised differently between sections (different authors); each remains self-contained.

## Software requirements


| Software          | Version used for the reproduced local workflows | Purpose                                           |
| ------------------- | ------------------------------------------------- | --------------------------------------------------- |
| Gmsh              | **4.15.2**                                      | Geometry and 2D mesh generation                   |
| GetDP             | **3.5.0**                                       | FE solution and post-processing                   |
| Python            | **3.9+** recommended                            | Parametric studies, nonlinear iteration and plots |
| NumPy, Matplotlib | Install as needed                               | Result processing and plots                       |

Some thermal source workflows were also developed with a GetDP **4.0 development build**; local runs were checked with GetDP 3.5.0. Reproducing all parameter sweeps may require matching the command/solver settings documented in the corresponding question folder.

On Windows, install Gmsh and GetDP and set their executable locations in **each new PowerShell terminal**. Replace the placeholders below with actual paths on your own computer:

```powershell
$gmsh = 'C:\YOUR_GMSH_FOLDER\gmsh.exe'
$getdp = 'C:\YOUR_GETDP_FOLDER\getdp.exe'

# The thermal Python scripts read these environment variables:
$env:GMSH_EXE = $gmsh
$env:GETDP_EXE = $getdp

Test-Path $gmsh
Test-Path $getdp
```

Both tests should return `True`. To install plotting dependencies:

```powershell
python -m pip install numpy matplotlib
```

A typical *single model* (example: the Section 2 ideal-screens model) is run **from its own folder**:

```powershell
cd '.\02_Electrodynamic\Ideal_screens'  # From the repository root
& $gmsh .\ABB_ideal.geo -2 -format msh2 -o .\ABB_ideal.msh
& $getdp .\ABB_ideal.pro -solve Electrodynamics
```

GetDP loads a mesh with the same basename as the main `.pro` file. Gmsh's `-format msh2` is used where required by the model workflow. For magnetic and thermal models, **follow the exact command in their dedicated README** instead of substituting the electrodynamic resolution name. For example, thermal cases may require `-pos ThermalOutputs` and explicit `-setnumber` options.

The automated thermal and nonlinear scripts invoke Gmsh/GetDP themselves. Run these scripts from their own case directories, following their READMEs. Each script may overwrite outputs with the same name.

## Inputs, results and reproducibility

- **Inputs:** `.geo` geometry and mesh definitions; `.pro` problems, materials, excitations, FE formulations and post-processing; `.py` automation/plotting.
- **Small results retained in Git:** useful `.csv`, `.dat`, `.txt` and `.png` result summaries, graphs and validation tables. Files such as `results.csv` may be overwritten by rerunning a study; make a copy before rerunning if needed.
- **Large generated files omitted from Git by default:** `.msh`, `.pre`, `.res`, `.pos` and transient solver logs. Meshes and field maps can be regenerated by running the corresponding study. To visualise regenerated `.pos` maps, open them in Gmsh.
- **Parameter sweeps:** some published comparisons rely on multiple runs; not every intermediate sweep or radial cut is currently archived. See the Section 2 README for the outstanding mesh and void-cut datasets. A single saved result must not be presented as a complete sweep.

## Optional VS Code extensions

VS Code is not required to execute the models. Helpful extensions are **vscode-gmsh** and **vscode-getdp** (syntax support), **Python** and **Pylance** (Python editing), and a Markdown preview extension. A CSV editor is convenient for viewing sweep tables. The **Jupyter, GitHub Codespaces, PDF Viewer, LaTeX and debugger extensions are not required** to reproduce the FEM runs; use them only if useful to your own workflow.
