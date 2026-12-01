# Case studies of the article

The scripts, models, solutions and figures behind the figures and Supplementary Table S2 of the Coxeter-MFV article. Every script loads the application modules from [`../src`](../src), so each result comes from the code that the applications run.

## Figures

| Figure | Content | Scripts | Outputs |
| --- | --- | --- | --- |
| 1 | How a model and its map share identifiers, nested compartments in two cells, and the web interface | [`figures/compose_figures.py`](figures/compose_figures.py), from the schematic [`fig1_schematic.svg`](figures/fig1_schematic.svg) and the screenshot [`fig1_interface.png`](figures/fig1_interface.png) | `figures/out/Figure1.*` |
| 2 | FBA, pFBA, CycleFreeFlux and FVA of Yeast9 on its map of the cytoplasm and mitochondrion | [`yeast9/solver_comparison.mjs`](yeast9/solver_comparison.mjs), which draws the added reactions with [`yeast9/figure_amino_acids.mjs`](yeast9/figure_amino_acids.mjs), then [`yeast9/verify_solver_comparison.py`](yeast9/verify_solver_comparison.py) and [`yeast9/compose_solver_figure.py`](yeast9/compose_solver_figure.py) | `yeast9/results/solver-comparison/`, `figures/out/Figure2.*` |
| 3 | Phenylalanine rescue of *E. coli* Δ*pheA* by *S. elongatus* (Zuñiga et al. 2020) | [`zuniga/coxeter_zuniga.mjs`](zuniga/coxeter_zuniga.mjs), then `figures/compose_figures.py` | `zuniga/results/`, `figures/out/Figure3.*` |
| 4 | SteadyCom community of four auxotrophic *E. coli* strains (Chan et al. 2017) | [`steadycom/coxeter_steadycom.mjs`](steadycom/coxeter_steadycom.mjs), then `figures/compose_figures.py` | `steadycom/results/`, `figures/out/Figure4.*` |

[`yeast9/results/solver-comparison/README.md`](yeast9/results/solver-comparison/README.md) describes the methods of Figure 2 and the reactions added to its map.

## Checks reported in Supplementary Table S2

| Check | Where |
| --- | --- |
| Yeast9 growth rate, minimum total flux and the 256 FVA endpoints of the mapped reactions, compared with COBRApy | `yeast9/verify_solver_comparison.py` writes `yeast9/results/solver-comparison/cobrapy_validation.json` |
| Growth rates and phenylalanine transfer of the rescue, compared with Supplementary Data 9 of Zuñiga et al. (2020), COBRApy and the COBRA Toolbox | [`../tools/zuniga`](../tools/zuniga), with `reproduce.py`, `reproduce_zuniga.m` and `validate.mjs` |
| SteadyCom maximum community growth rate and the abundance range of each strain | `steadycom/results/coxeter_steadycom_summary.json` |

## Inputs

The Yeast9 scripts read the yeast-GEM 9.1.1 SBML in [`../data/yeast-GEM-9.1.1`](../data/yeast-GEM-9.1.1), its COBRA JSON and the 115-reaction starting map in [`yeast9/models`](yeast9/models), and the curated map in [`../models/maps`](../models/maps). The 128-reaction map of Figure 2 is `yeast9/results/solver-comparison/figure_map.json`.

The Zuñiga script downloads the original MAT files of the authors from their repository and checks them against fixed SHA-256 hashes. These files are not redistributed here.

The SteadyCom script reads the four strain models and the map in [`../models/published/steadycom-ecoli-auxotrophs`](../models/published/steadycom-ecoli-auxotrophs).

## Running

Install the locked Node.js dependencies once from the repository root with `npm ci`. The Python scripts need COBRApy 0.29 with GLPK, matplotlib and Pillow, and the figure scripts need Firefox on the `PATH` to render each figure as PNG. Each script writes its outputs next to itself, so it can be run from any folder. From the repository root:

```bash
node paper/yeast9/solver_comparison.mjs
python paper/yeast9/verify_solver_comparison.py
python paper/yeast9/compose_solver_figure.py
node paper/zuniga/coxeter_zuniga.mjs
node paper/steadycom/coxeter_steadycom.mjs
python paper/figures/compose_figures.py
```

The Zuñiga script needs internet access to download the source models. `fig1_interface.png` is a screenshot of the web application, taken as described at the top of `compose_figures.py`.

## References

- Chan,S.H.J., Simons,M.N. and Maranas,C.D. (2017) SteadyCom: predicting microbial abundances while ensuring community stability. PLoS Comput. Biol., 13, e1005539. https://doi.org/10.1371/journal.pcbi.1005539
- Zhang,C., Sánchez,B.J., Li,F., Eiden,C.W.Q., Scott,W.T., Liebal,U.W., Blank,L.M., Mengers,H.G., Anton,M., Rangel,A.T. et al. (2024) Yeast9: a consensus genome-scale metabolic model for *S. cerevisiae* curated by the community. Mol. Syst. Biol., 20, 1134-1150. https://doi.org/10.1038/s44320-024-00060-7
- Zuñiga,C., Li,T., Guarnieri,M.T., Jenkins,J.P., Li,C.T., Bingol,K., Kim,Y.M., Betenbaugh,M.J. and Zengler,K. (2020) Synthetic microbial communities of heterotrophs and phototrophs facilitate sustainable growth. Nat. Commun., 11, 3803. https://doi.org/10.1038/s41467-020-17612-8
