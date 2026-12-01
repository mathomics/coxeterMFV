# *Synechococcus elongatus* and *Escherichia coli* Δ*pheA*

An *E. coli* mutant that cannot synthesize phenylalanine grows in coculture with *S. elongatus* PCC 7942 cscB⁺, which supplies the phenylalanine.

Coxeter-MFV solves the original models of the authors and reproduces their predictions within an absolute tolerance of 10⁻⁸. The Δ*pheA* mutant does not grow alone. In coculture, *E. coli* grows at 0.077574 h⁻¹ and *S. elongatus* at 0.034848 h⁻¹, and phenylalanine passes from *S. elongatus* to *E. coli* at 0.014372 mmol gDW⁻¹ h⁻¹. As a reference, wild-type *E. coli* grows alone at 0.087972 h⁻¹. The monoculture and coculture scenarios keep the different media of the original files, with glucose uptake bounds of 1 and 0.1 mmol gDW⁻¹ h⁻¹.

## Files

| File | Contents |
| --- | --- |
| `manifest.json` | The community, the source files and their checksums |
| `map.json` | The map of the community |
| `results.json` | The solutions computed by Coxeter-MFV |

## Source models

The models of the authors are not redistributed here. The applications download the two MATLAB files from the repository of the authors at a fixed revision and check their SHA-256 checksums before use.

| Item | Value |
| --- | --- |
| Repository | https://github.com/CZLaboratory/SyntheticMicrobialCommunities |
| Revision | `5c53e44d56118e9ce2f197aa6c2a5ee25d63ee75` |
| Files | `M-models.mat` and `CM-modelsKO.mat` |
| Numerical reference | Supplementary Data 9 of the article, row pheA/b2599 |

## Reference

Zuñiga,C., Li,T., Guarnieri,M.T., Jenkins,J.P., Li,C.T., Bingol,K., Kim,Y.M., Betenbaugh,M.J. and Zengler,K. (2020) Synthetic microbial communities of heterotrophs and phototrophs facilitate sustainable growth. Nat. Commun., 11, 3803. https://doi.org/10.1038/s41467-020-17612-8

[`data/README.md`](../../data/README.md) gives the terms of the article and the source models.
