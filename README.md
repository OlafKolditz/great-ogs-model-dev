# GREAT cell – OGS input files of the model development paper

OpenGeoSys (OGS) project files and meshes for the simulations in the manuscript
"A model testing strategy for THM coupled processes in crystalline rocks" (DECOVALEX-2027 SAFENET-2),
version 2, December 2026 (`great_model_development_v2`).

The tests simulate a disc of intact greywacke in the GREAT cell. They build up the coupling of thermal (T),
hydraulic (H) and mechanical (M) processes step by step. All simulations were run with **OGS 6.5.9**.

## Run a case

Each folder contains all the meshes it needs. For example:

```
cd THM1
mkdir out
ogs -o out THM1-GW-Sc1-T20.prj
```

The single-process tests take less than 2 minutes. THM1 and THM2 took 68 to 83 minutes per case in our runs.

## Notebooks

Each folder except `KO` contains a Jupyter notebook next to the project files. It shows the scenario and the analytical or reference solution, builds the
mesh and the OGS project files, runs OGS and reproduces the figure of the manuscript.

| Notebook | Test | OGS run time (2 cores) |
|---|---|---|
| [`T1_heat_conduction.ipynb`](T1/T1_heat_conduction.ipynb) | T1 | 1 min |
| [`T2_inlet_heat_source.ipynb`](T2/T2_inlet_heat_source.ipynb) | T2 | 1 min |
| [`H1_radial_flow.ipynb`](H1/H1_radial_flow.ipynb) | H1 | 1 min |
| [`M1_elastic_disc.ipynb`](M1/M1_elastic_disc.ipynb) | M1 | < 1 min |
| [`TM1_thermal_stress.ipynb`](TM1/TM1_thermal_stress.ipynb) | TM1 | 9 min |
| [`TH1_heat_transport.ipynb`](TH1/TH1_heat_transport.ipynb) | TH1 | 5 min |
| [`HM1_undrained_loading.ipynb`](HM1/HM1_undrained_loading.ipynb) | HM1 | 15 min |
| [`HM2_injection_under_load.ipynb`](HM2/HM2_injection_under_load.ipynb) | HM2 | 19 min |
| [`THM1_thermal_pressurisation.ipynb`](THM1/THM1_thermal_pressurisation.ipynb) | THM1 | 45 min |
| [`THM2_hot_cold_injection.ipynb`](THM2/THM2_hot_cold_injection.ipynb) | THM2 | 52 min |

```
pip install ogs==6.5.9 gmsh pyvista scipy pandas matplotlib jupyter
jupyter lab
```

Clone the whole repository: the notebooks use the images in `figures` and compare their project files with those in the same folder. They write
their meshes, project files and results to a subfolder `out_notebook`. The notebooks make their own mesh, so their results differ slightly from
those of the project files in the repository.

## Specification (version 2)

| Parameter | Scenario 1 (`Sc1`), radioactive waste | Scenario 2 (`Sc2`), geothermal |
|---|---|---|
| Initial temperature T0 | 20 °C | 150 °C |
| Inlet temperature T_in | 90 °C | 15 °C |
| Injection rate Q0 (steady wall pressure 40 MPa) | 0.21 ml/min | 0.99 ml/min |
| Mass rate in the 2D model, per metre of thickness | 1.65e-5 kg/(s m) | 8.27e-5 kg/(s m) |

Both scenarios:

- **Load A:** 50 MPa + 10 MPa · |cos θ| at the centres of the eight pressure elements (PEE 1–8: 60.0, 59.2, 57.1, 53.8,
  50.0, 53.8, 57.1, 59.2 MPa); the elements between them (DSS) carry the mean of their neighbours.
- **Perimeter:** free to deform under Load A.
- **Test time:** 2 h from t = 0.
- **Drained start** (HM2, THM1, THM2, KO): Load A is applied in a loading phase before t = 0, so that its pore pressure has
  dissipated when the test starts. Evaluate the results for t ≥ 0. Strains include the load strain. HM1 applies Load A as a
  step at t = 0; M1 and TM1 keep p = 0 at all nodes.

Rock and water properties are listed in Appendix C of the manuscript.

## Cases

| Folder | Section | Test | OGS process | Project files | Reference |
|---|---|---|---|---|---|
| `T1` | 3.1.1 | borehole wall at T_in, conduction | `HEAT_CONDUCTION` | Sc1, Sc2 | radial conduction series |
| `T2` | 3.1.2 | inlet heat source at the wall | `HEAT_CONDUCTION` | Sc1, Sc2 | radiation-condition series |
| `H1` | 3.1.3 | injection, rigid disc | `LIQUID_FLOW` | Sc1, Sc2 | Thiem, transient series |
| `M1` | 3.1.4 | Load A, drained | `THERMO_HYDRO_MECHANICS` (`-THM`), `SMALL_DEFORMATION` (`-SD`) | one load case, two processes | elastic disc |
| `TM1` | 3.2.1 | Load A, wall at T_in, no flow | `THERMO_HYDRO_MECHANICS` | Sc1, Sc2 | thermoelastic cylinder |
| `TH1` | 3.2.2 | injection and inlet heat source, rigid disc | `THERMO_HYDRO_MECHANICS` | Sc1, Sc2 | radial heat transport |
| `HM1` | 3.2.3 | Load A as a step, isothermal | `THERMO_HYDRO_MECHANICS` | Sc1, Sc2 | poroelastic solution (Skempton, Mandel–Cryer) |
| `HM2` | 3.2.4 | Load A and injection, isothermal | `THERMO_HYDRO_MECHANICS` | Sc1, Sc2 | Thiem, poroelastic borehole |
| `THM1` | 3.3 | Load A, wall at T_in, no injection | `THERMO_HYDRO_MECHANICS` | Sc1, Sc2 | TM1 |
| `THM2` | 3.3 | Load A, injection and inlet heat source | `THERMO_HYDRO_MECHANICS` | Sc1, Sc2 | superposition of TH1 and HM2 |
| `KO` | 5 | THM1 and THM2 with one coupling switched off | `THERMO_HYDRO_MECHANICS` | 24 | full model (`-base`) |

### KO: one coupling switched off

These runs use a coarser time grid than THM1 and THM2 (85 steps from t = 0), so compare them with their own `-base` runs.

| Suffix | Switched off |
|---|---|
| `-base` | nothing (full model) |
| `-noTM` | thermal expansion of the rock |
| `-noBf` | thermal expansion of the pore water |
| `-noMu` | temperature dependence of the viscosity |
| `-noHM` | Biot coupling between pore pressure and deformation |
| `-noHT` | inlet heat source (THM2 only) |
| `-noPw` | injection pressure as load on the borehole wall (THM2 only) |

## File names

`THM2-GW-Sc2-T150-noPw.prj`: test, rock (GW = greywacke), scenario, initial temperature in °C, variant.
`Tin90` / `Tin15` is the inlet temperature in °C, and `pw40` marks the injection rate for a wall pressure of 40 MPa.

## Meshes

2D horizontal section in plane strain, disc radius 0.1 m, open borehole of radius 2 mm (not meshed).
T1, T2 and H1 use the linear version of the mesh, all other tests the quadratic one.

| File | Content |
|---|---|
| `domain.vtu` | disc |
| `domain_all.vtu` | all nodes of the disc, used to fix a variable that is switched off |
| `borehole_wall.vtu`, `outer_boundary.vtu` | borehole wall and perimeter |
| `PEE_1.vtu` … `PEE_8.vtu`, `DSS_1.vtu` … `DSS_8.vtu` | perimeter segments for Load A |
| `fix_bottom.vtu`, `fix_left.vtu` | points that prevent rigid-body motion |
| `probe_circle.vtu` | monitoring circle, radius 65 mm |

## Changes against version 1

T_in of Scenario 1 from 100 to 90 °C, T0 of Scenario 2 from 200 to 150 °C, higher Load A, injection rates for a wall pressure of
40 MPa (before: 16.8 MPa), drained start, injection pressure also acting as load on the borehole wall (HM2, THM2), and
the new variant `-noPw`. The version 1 files are in the Git history.
