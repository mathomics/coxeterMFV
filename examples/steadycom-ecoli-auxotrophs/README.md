# Four auxotrophic *Escherichia coli* strains

Four strains of *E. coli*, each based on iAF1260, cannot grow alone. Ec1 and Ec4 require lysine and methionine, and Ec2 and Ec3 require arginine and phenylalanine. Each strain exports one amino acid, arginine (Ec1), lysine (Ec2), methionine (Ec3) or phenylalanine (Ec4). SteadyCom finds the abundances at which the four strains grow together at one rate.

With a bisection tolerance of 10⁻⁶ h⁻¹, Coxeter-MFV finds a maximum community growth rate of 0.73599 h⁻¹, the value that the SteadyCom tutorial reports. The range search of the interface stops after 20 linear programs at 0.7359848 h⁻¹, which the Coxeter-MFV article gives as 0.735 h⁻¹. At the maximum rate, Ec2 accounts for 0.325 of the biomass, Ec1 for 0.253, Ec4 for 0.237 and Ec3 for 0.185, and eight amino acid transfers connect the strains through the shared medium.

## Files

| File | Contents |
| --- | --- |
| `manifest.json` | The community, its members and its medium |
| `model-Ec1.json` to `model-Ec4.json` | The four strains, each the iAF1260 model with its knockouts |
| `map.json` | The map of the community, with one cell per strain and its knockouts marked |
| `preview-Ec1.json` to `preview-Ec4.json` | Maps of the central metabolism of each strain |
| `media.csv`, `bounds.csv` | Medium and bounds of the community |

## References

- Chan,S.H.J., Simons,M.N. and Maranas,C.D. (2017) SteadyCom: predicting microbial abundances while ensuring community stability. PLoS Comput. Biol., 13, e1005539. https://doi.org/10.1371/journal.pcbi.1005539
- Feist,A.M., Henry,C.S., Reed,J.L., Krummenacker,M., Joyce,A.R., Karp,P.D., Broadbelt,L.J., Hatzimanikatis,V. and Palsson,B.Ø. (2007) A genome-scale metabolic reconstruction for *Escherichia coli* K-12 MG1655 that accounts for 1260 ORFs and thermodynamic information. Mol. Syst. Biol., 3, 121. https://doi.org/10.1038/msb4100155

The strains combine the iAF1260 model with the knockouts of the SteadyCom tutorial, so cite both works when you use them. [`data/README.md`](../../data/README.md) gives the terms of these files.
