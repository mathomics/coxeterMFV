# Data

Original source data used by the examples, and the source and terms of every dataset in this repository.

## In this folder

| Folder | Contents | Source | License |
| --- | --- | --- | --- |
| [`yeast-GEM-9.1.1`](yeast-GEM-9.1.1) | The Yeast9 model, release 9.1.1, in SBML Level 3 with the FBC package, with 4105 reactions, 2748 metabolites and 1143 genes | [SysBioChalmers/yeast-GEM](https://github.com/SysBioChalmers/yeast-GEM) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

## Elsewhere in the repository

| Data | Location | Source | Terms |
| --- | --- | --- | --- |
| Five teaching models, the cores of *E. coli*, *S. cerevisiae*, *Synechocystis*, *Methanosarcina* and *Lactococcus lactis*, and their scenarios | [`models`](../models) | Written for Coxeter-MFV from the descriptions in `tools/species` | MIT, as the code |
| Yeast9 in COBRA JSON | [`examples/yeast9-cytosol-mitochondria-peroxisome`](../examples/yeast9-cytosol-mitochondria-peroxisome) | Converted from the release above | CC BY 4.0 |
| *D. vulgaris* and *M. maripaludis* | [`examples/stolyar-2007-syntrophy`](../examples/stolyar-2007-syntrophy) | Supplement of Stolyar et al. (2007) | Not yet recorded. Cite the article. |
| Four auxotrophic *E. coli* strains | [`examples/steadycom-ecoli-auxotrophs`](../examples/steadycom-ecoli-auxotrophs) | iAF1260 with the knockouts of Chan et al. (2017) | Not yet recorded for the iAF1260 source and the tutorial files. Cite both works. |
| Nine-species gut community | [`examples/steadycom-gut-nine`](../examples/steadycom-gut-nine) | Community model of Chan et al. (2017) | The article is CC BY. Not yet recorded for the workbook and the underlying models. |
| *S. elongatus* and *E. coli* Δ*pheA* | Downloaded at run time, not stored here | Repository of Zuñiga et al. (2020) | The article and its supplement are CC BY 4.0. No license is assumed for the MATLAB models, which are not redistributed. |

The maps of the examples were drawn with Coxeter-MFV for this repository.

## Terms

The MIT License of this repository does not cover third-party models and data. A citation gives attribution but does not grant the right to redistribute a model. The Yeast9 license is kept in [`yeast-GEM-9.1.1/LICENSE.md`](yeast-GEM-9.1.1/LICENSE.md). The manifests in [`models/published`](../models/published) describe the member files, medium, bounds and source revisions of the published communities, and [`examples`](../examples) holds copies of their files ready to import.
