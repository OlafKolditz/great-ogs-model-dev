# ogs-model-dev – OGS input files of the model development paper

Input files (OGS project files and meshes) of all OGS simulations referenced in
`paper/model-dev/great_model_development_v1.tex` (GREAT cell, greywacke, Scenario 1: T0 20 °C, T_in 100 °C;
Scenario 2: T0 200 °C, T_in 15 °C; injection Q0 = 0.087 / 0.53 ml/min). OpenGeoSys 6.5.9.
Copied 22.12.2026 from `SC2-v2/<test>/simulation` (only the greywacke cases used in the paper; gneiss and
superseded cases remain in SC2-v2). Each folder is self-contained: run `ogs -o out <case>.prj` in the folder.

| Folder | Paper section | Process | Cases | Reference |
|---|---|---|---|---|
| T1   | 3.1.1 T process | HEAT_CONDUCTION (linear mesh) | T1-GW-Sc{1,2} | Fourier–Bessel series (Carslaw & Jaeger) |
| T2   | 3.1.2 T process with inlet heat source | HEAT_CONDUCTION, Robin | T2-GW-Sc{1,2}-pT | radiation-condition series |
| H1   | 3.1.3 H process | LIQUID_FLOW (linear mesh) | H1-GW-Sc{1,2}-pT | Thiem + transient series |
| M1   | 3.1.4 M process | THERMO_HYDRO_MECHANICS (T, p fixed) and SMALL_DEFORMATION | M1-GW-A-PEEDSS-{THM,SD} | Michell/Poisson integral + Kirsch |
| TM1  | 3.2.1 TM coupling | THERMO_HYDRO_MECHANICS | TM1-GW-Sc{1,2} | thermoelastic hollow cylinder + M1 |
| TH1  | 3.2.2 TH coupling | THERMO_HYDRO_MECHANICS (u = 0) | TH1-GW-Sc{1,2} | Avdonin series |
| HM1  | 3.2.3 HM coupling: loading | THERMO_HYDRO_MECHANICS (T fixed) | HM1-GW-Sc{1,2} | Biot (Laplace domain) |
| HM2  | 3.2.4 HM coupling: loading and injection | THERMO_HYDRO_MECHANICS (T fixed) | HM2-GW-Sc{1,2} | Biot + poroelastic injection |
| THM1 | 3.3 Level 3, THM1 | THERMO_HYDRO_MECHANICS, IF97 water | THM1-GW-Sc{1,2} | superposition TM1 + HM1 |
| THM2 | 3.3 Level 3, THM2 | THERMO_HYDRO_MECHANICS, IF97 water | THM2-GW-Sc{1,2} | superposition TH1 + HM2 |
| KO   | 5 Conclusions: remove-one-coupling runs (Table 2, Fig. 13) | THERMO_HYDRO_MECHANICS, 85 steps | THM{1,2}-GW-Sc{1,2}-{base,noTM,noBf,noMu,noHM,noHT} | full model (base) |

Mesh (c): open borehole r_bh = 2 mm, disc R = 0.1 m; boundary meshes PEE_1..8 / DSS_1..8 (Load A),
borehole_wall, outer_boundary, probe_circle (r_p = 65 mm), fix_bottom / fix_left (rigid-body motion), domain_all.

Generators and post-processing (in SC2-v2): T1/workflow, T2/workflow, H1, M1, coupled/make_coupled_prj.py,
coupled/make_ko_prj.py, coupled/post_*.py, coupled/ref/ (analytical solutions), coupled/mohr.py.
Results: SC2-v2/<test>/results.
