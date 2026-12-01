# Nine-species gut community

Nine bacteria of the human gut, among them *Bacteroides thetaiotaomicron*, *Faecalibacterium prausnitzii* and *Escherichia coli*, share one medium and the products of fiber degradation.

The community model is imported from the workbook of the authors and checked against their own exports. It has 11009 reactions, 8160 metabolites and nine species. The map draws 1171 of these reactions in nine cells, with the substrates that each species takes up and the fermentation products that it releases.

## Files

| File | Contents |
| --- | --- |
| `manifest.json` | The community, its members and its medium |
| `map.json` | The map of the community |
| `model-*.json` | The nine members as COBRA models |
| `preview-*.json` | Small maps of each member |
| `media.csv`, `bounds.csv` | Medium and bounds of the community |

## Reference

Chan,S.H.J., Simons,M.N. and Maranas,C.D. (2017) SteadyCom: predicting microbial abundances while ensuring community stability. PLoS Comput. Biol., 13, e1005539. https://doi.org/10.1371/journal.pcbi.1005539

The models are converted from the community model distributed with the article, so cite the article when you use them. The map was drawn with Coxeter-MFV. [`data/README.md`](../../data/README.md) gives the terms of these files.
