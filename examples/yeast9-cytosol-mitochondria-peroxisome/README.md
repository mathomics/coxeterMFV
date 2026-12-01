# Yeast9 compartments

This example combines the yeast-GEM 9.1.1 model of *Saccharomyces cerevisiae* with a Coxeter-MFV map of selected pathways in the cytoplasm, mitochondrion and peroxisome. The map draws 135 reactions and 408 metabolite nodes. The model has 4105 reactions, 2748 metabolites and 1143 genes.

## Opening the example

1. Open the web application or the Windows application.
2. Import the model with **File › Import › Model** and select `yeastgem_v9.1.1-edited.json`.
3. Import the map with **File › Import › Map JSON** and select `yeast9_cytosol_mitochondria_peroxisome.json`.
4. Choose the objective and conditions, and run an analysis from **Simulate**.

The JSON model was converted from the SBML release in [`data/yeast-GEM-9.1.1`](../../data/yeast-GEM-9.1.1). It has the same reactions, coefficients, bounds and objective as the SBML file, and the objective is the biomass reaction `r_2111`. The map is a separate file, so changes to the drawing do not change the model.

## Source and terms

The yeast-GEM authors release the model under CC BY 4.0, and the license is kept in [`data/yeast-GEM-9.1.1/LICENSE.md`](../../data/yeast-GEM-9.1.1/LICENSE.md). Credit the yeast-GEM authors when you reuse this example.

| File | SHA-256 |
| --- | --- |
| `yeastgem_v9.1.1-edited.json` | `1cda4ad32f400afc53cc0224a5df00d4ff6b3531274066c9b0788b3bd7f5ed24` |
| `yeast9_cytosol_mitochondria_peroxisome.json` | `99014b5378d7619988ff9bea773debfeb43b729f1ddaf45400d0a7d5c409bf06` |

## Reference

Zhang,C., Sánchez,B.J., Li,F., Eiden,C.W.Q., Scott,W.T., Liebal,U.W., Blank,L.M., Mengers,H.G., Anton,M., Rangel,A.T. et al. (2024) Yeast9: a consensus genome-scale metabolic model for *S. cerevisiae* curated by the community. Mol. Syst. Biol., 20, 1134-1150. https://doi.org/10.1038/s44320-024-00060-7

The model files come from [yeast-GEM release 9.1.1](https://github.com/SysBioChalmers/yeast-GEM/releases/tag/v9.1.1).
