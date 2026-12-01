# *Desulfovibrio vulgaris* and *Methanococcus maripaludis*

*D. vulgaris* oxidizes lactate to acetate, carbon dioxide and hydrogen, which is favorable only while the hydrogen concentration stays low. *M. maripaludis* keeps it low by converting hydrogen to methane. Without sulfate, neither organism grows on lactate alone.

The joint model is read from the four CellNetAnalyzer files of the supplement of the article. It has 180 reactions and 163 metabolites, with the bounds, objective coefficients and 15 measured rates of the supplement.

## Files

| File | Contents |
| --- | --- |
| `manifest.json` | The community, its members and its medium |
| `joint-model.json` | The joint model of the supplement |
| `model-Dv.json`, `model-Mm.json` | The two members as separate COBRA models |
| `map.json` | The map of the community, with both models drawn completely |
| `preview-Dv.json`, `preview-Mm.json` | Maps of the two members |
| `media.csv`, `bounds.csv` | Medium and bounds of the community |

## Reference

Stolyar,S., Van Dien,S., Hillesland,K.L., Pinel,N., Lie,T.J., Leigh,J.A. and Stahl,D.A. (2007) Metabolic modeling of a mutualistic microbial community. Mol. Syst. Biol., 3, 92. https://doi.org/10.1038/msb4100131

The models are derived from the supplementary material of the article, so cite the article when you use them. [`data/README.md`](../../data/README.md) gives the terms of these files.
