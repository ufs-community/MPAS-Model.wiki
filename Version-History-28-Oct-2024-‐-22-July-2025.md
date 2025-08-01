**Note**: This version history only extends back to this repository's merge on October 28, 2024 with the MPAS-Dev/MPAS-Model v8.2.2 release. Changes from the MPAS-Dev/MPAS-Model version prior to then are not captured here; please review the PR history for details.

<google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->
PR | Short description | Developer | Version | Commit Hash | Commit Date
-- | -- | -- | -- | -- | --
147 | Scale leaf area index values by 10 when generating static file | Evans | 8.3-1.8 | c9b9b10 | 22 July 2025
137 | Add variables from restart to da_state stream | Ge | 8.3.0-1.7 | 2b7e859 | 16 July 2025
141 | Pass build flags from the environment to the Makefile | Ge | 8.3.0-1.6 | 103d40b | 9 July 2025
142 | Fix for log write for soil moisture | Ge | 8.3.0-1.5 | 387c517 | 9 July 2025
130 | Hail size tuning | Jensen | 8.3.0-1.4 | a339125 | 3 July 2025
131 | GFL submodule and GF restoration | Li | 8.3.0-1.3 | 6cdb9e6 | 1 July 2025
143 | Namelist control of LBC vertical velocity | Barlage | 8.3.0-1.2 | 503e9fa | 30 June 2025
136 | Changes for DA cycling | Smirnova | 8.3.0-1.1 | 1563908 | 27 June 2025
140 | v8.3 merge | Barlage | 8.3.0-1.0 | 845e283 | 25 June 2025
138 | v8.2.3 merge | Barlage | 8.2.3-3.12 | e25bd24 | 10 June 2025
127 | RUC submodule | Smirnova | 8.2.2-3.11 | 77e4523 | 20 May 2025
116 | Fixes for convection_permitting | Barlage | 8.2.2-3.10 | 41e9a3f | 14 May 2025
125 | Re-sync with MPAS-Dev v8.2.2 | Barlage | 8.2.2-3.9 | e39a1a8 | 12 May 2025
124 | Physics directory reorganization | Toy | 8.2.2-3.8 | a05a126 | 12 May 2025
n/a | Updated CODEOWNERS | Evans | n/a | ec54e49 | 8 May 2025
122 | MYNN-EDMF/sfclayer tuning for 10-m winds and tropics | Olson | 8.2.2-3.7 | df5672d | 7 May 2025
118 | Bug fix enabling UGWP to run when YSU GWD static fields are zero | Toy | 8.2.2-3.6 | ccc0c63 | 28 April 2025
119 | Fix NoahMP soil state initialization | Barlage | 8.2.2-3.5 | 2898cd6 | 24 April 2025
117 | Add knob_ugwp_tauamp UGWP variable as a namelist option | Toy | 8.2.2-3.4 | d0d3d50 | 23 April 2025
113 | MYNN TKE LBC and Pr limit | Olson | 8.2.2-3.3 | e0fb914 | 17 April 2025
115 | Add dzs to output for MPASSIT | Ge | 8.2.2-3.2 | 9393bb0 | 16 April 2025
110 | TEMPO hail diagnostics | Jensen | 8.2.2-3.1 | d5a63fa | 15 April 2025
108 | Add ML component to TEMPO for cloud droplet number concentration prediction | Jensen | 8.2.2-3.0 | acf2e52 | 14 April 2025
107 | GF subsidence spreading to the neighboring two rows | Li | 8.2.2-2.12 | a07354c | 4 April 2025
105 | Correct initialization of snow on sea ice. | Smirnova | 8.2.2-2.11 | fba865e | 26 Mar 2025
104 | Fix for variable density snow accumulation with RUC LSM | Smirnova | 8.2.2-2.10 | 201de47 | 26 Mar 2025
98 | Update to MYNN-EDMF to add re-indexed arrays and temperature tendency change | Olson | 8.2.2-2.9 | 08f6755 | 20 Mar 2025
97 | Bug fixes in seaice treatment when frac_seaice=false. and with RUC ice model | Smirnova | 8.2.2-2.8 | 93fe9df | 12 Mar 2025
70 | Add freezing rain to TEMPO | Jensen | 8.2.2-2.7 | 3dfb303 | 23 Feb 2025
90 | Enable compilation with Cmake | Ge | 8.2.2-2.6 | 041ea96 | 12 Feb 2025
94 | RUC LSM 2-m flux diagnostics | Smirnova | 8.2.2-2.5 | 3c4f7bb | 12 Feb 2025
91 | New MYNN options/defaults | Olson | 8.2.2-2.4 | 09edadc | 7 Feb 2025
87 | Merge Laura Fowler's NoahMP and surface diagnostics updates | Barlage | 8.2.2-2.3 | 0e24cc1 | 6 Feb 2025
83 | mesoscale_reference and other reproducibility | Barlage | 8.2.2-2.2 | 05a21f1 | 31 Jan 2025
86 | Update RUC LSM soil resistance to evaporation | Smirnova | 8.2.2-2.1 | 208591c | 29 Jan 2025
79 | Fix and tuning for water-friendly aerosol surface emissions | Jensen | 8.2.2-2.0 | ccfe218 | 28 Jan 2025
82 | Versioning GSL code | Barlage | 8.2.2-1.1 | ea30d9c | 23 Jan 2025
71 | New GF scale-awareness approach | Li/Grell | 8.2.2-1.0 (unofficial) | 68210cd | 21 Jan 2025
74 | MYNN-EDMF stratus/subgrid cloud updates & miscellaneous mods | Olson | n/a | d469f0e | 19 Dec 2024
73 | Bug fixes for UGWP | Toy | n/a | df234a6 | 9 Dec 2024
60 | Non-stationary GWD, updated orographic GWD | Toy | n/a | f23f980 | 2 Dec 2024
69 | Fix TEMPO aerosol initialization | Jensen | n/a | 26ef990 | 20 Nov 2024
67 | Allow GSL atmosphere_model to run with NCAR init files | Barlage | n/a | e15439c | 8 Nov 2024
64 | MYNN-EDMF submodularization | Olson | n/a | ade0856 | 6 Nov 2024
63 | Small change in RUC LSM transpiration function | Smirnova | n/a | bbc6942 | 5 Nov 2024
62 | Initialize aerosols for TEMPO | Jensen | n/a | 05d4a91 | 30 Oct 2024
61 | Update snow accumulation units in RUC LSM | Smirnova | n/a | 4b62e36 | 30 Oct 2024
59 | TEMPO lookup tables | Jensen | n/a | b6ee950 | 30 Oct 2024
58 | MPAS v8.2.2 code merge | Derrico | 8.2.2-0.0 (unofficial) | 9b301f9 | 28 Oct 2024