# Yeast9 solver comparison

Figure 2 of the article compares FBA, pFBA and CycleFreeFlux on the Yeast9 map and shows FVA ranges with pFBA fluxes. The three map panels use the light theme and show the same region, the mitochondrion and the adjacent cytoplasm, where the solutions differ. Each panel labels five reactions with their flux, the second aconitase step (r_0280), mitochondrial NAD-dependent isocitrate dehydrogenase (r_0658), cytosolic NADP-dependent isocitrate dehydrogenase (r_0659), and the external (r_0770) and internal (r_0773) NADH dehydrogenases of the inner mitochondrial membrane. The figure hides the compartment labels of the map, which the crop would cut, and names the two compartments itself. All figure text uses Arial.

## Files

The composed figure is `paper/figures/out/Figure2.svg`, with `Figure2.html` and `Figure2.png`, written by `paper/yeast9/compose_solver_figure.py`. This folder holds the files below.

| File | Contents |
| --- | --- |
| `map_fba.svg`, `map_pfba.svg`, `map_cyclefree.svg` | The whole map panels |
| `intervals_selected.svg`, `intervals_selected.png` | FVA ranges and pFBA fluxes of panel D |
| `figure_map.json` | The 128-reaction map of the figure, which Coxeter-MFV opens |
| `comparison.json`, `fluxes_and_ranges.csv` | All mapped fluxes, FVA ranges, settings and source hashes |
| `tca_diagnostic.json` | Alternatives in the TCA cycle, with their bounds, stoichiometry and fluxes |
| `amino_acid_diagnostic.json` | Exchange bounds and tRNA charging of the 20 standard amino acids in the three solutions, and the active boundary reactions of the model |
| `cobrapy_fva.csv`, `cobrapy_validation.json` | The FVA reference from COBRApy 0.29.0 with GLPK, and its comparison with Coxeter-MFV |

## Map

The figure map adds 13 model reactions to the 115-reaction map in `paper/yeast9/models`, and the model and its bounds are unchanged. Direct citrate hydroxymutase (r_4262) and mitochondrial NADP-dependent isocitrate dehydrogenase (r_2131) keep their geometry from the curated map `models/maps/yeast9-9-1-1.json`. They are drawn because pFBA converts citrate to isocitrate through r_4262, while the two aconitase steps r_0302 and r_0280 carry no flux. Cytosolic NADP-dependent isocitrate dehydrogenase (r_0659) is drawn because FBA and CycleFreeFlux use it instead of the mitochondrial NAD-dependent enzyme. FBA can also route flux of the TCA cycle through cytosolic reactions and mitochondrial transport reactions, so the steps of the mitochondrial cycle need not carry the same flux.

Ten further reactions complete active routes of amino acid synthesis, r_0471, r_0476, r_0468, r_0473, r_1887, r_0957, r_0029, r_0699, r_1596 and r_0663. `figure_amino_acids.mjs` draws them and r_0659 from the model stoichiometry, and the geometry of the starting map is kept.

## Panel D reaction labels

| Label | Model reaction |
| --- | --- |
| Glucose exchange | r_1714 |
| PYK [c] | r_0962 |
| ADH [c] | r_2115 |
| Pyruvate transport [c,m] | r_2034 |
| ACO step 1 [m] | r_0302 |
| ACO direct [m] | r_4262 |
| IDH NAD [m] | r_0658 |
| IDH NADP [m] | r_2131 |
| IDH NADP [c] | r_0659 |
| External NADH DH [c,m] | r_0770 |
| Internal NADH DH [m] | r_0773 |
| ATP synthase [c,m] | r_0226 |
| MDH [c] | r_0714 |
| ACOX [p] | r_0123 |
| GDH NADP [c] | r_0471 |
| Gln synthetase [c] | r_0476 |
| Argininosuccinate lyase [c] | r_0207 |
| Val transaminase [m] | r_1088 |
| Ile transaminase [c] | r_0663 |
| Leu transaminase [c] | r_0699 |

## Amino acid synthesis

All 20 standard amino acid exchange reactions have a lower bound of 0 and an upper bound of 1000. Their coefficient is −1, so uptake would need a negative flux and is blocked. No amino acid is taken up in any of the three solutions, and glycine is secreted at about 0.006609 mmol gDW⁻¹ h⁻¹. Glucose is the only organic input that carries flux. All 20 cytosolic aminoacyl-tRNA charging fluxes are positive, as protein synthesis requires.

Some pathways that look inactive carry fluxes much smaller than the respiratory fluxes, and others are inactive alternatives to the route in use. The pFBA solution has the synthesis fluxes below.

| Route | Model reactions | Flux magnitude (mmol gDW⁻¹ h⁻¹) |
| --- | --- | ---: |
| Glutamate synthesis | r_0471 | 0.448583 |
| Glutamine synthesis | r_0476 | 0.084746 |
| Proline synthesis | r_0468, r_0473, r_1887, r_0957 | 0.014584 |
| Cytosolic terminal steps of leucine synthesis | r_0029, r_0699 | 0.029401 |
| Export of the isoleucine precursor and cytosolic transamination | r_1596, r_0663 | 0.021531 |

The mitochondrial terminal transaminases r_0664 and r_0700 carry no flux here, and the cytosolic alternatives synthesize isoleucine and leucine. The mapped mitochondrial proline oxidase r_0940 and P5C dehydrogenase r_0012 degrade proline, so their lack of flux does not mean that proline is not synthesized. Peroxisomal fatty acid oxidation also carries no flux on glucose. No pathway was forced to carry flux with an arbitrary lower bound.

## TCA cycle

The sum of r_0302 and r_0280 equals r_4262, because the cis-aconitate and water terms cancel. Minimizing the sum of absolute fluxes therefore favors the single reaction over the two equivalent steps when its bounds allow the same conversion, and here r_4262 stays well below its upper bound.

| Reaction | FBA | pFBA | CycleFreeFlux |
| --- | ---: | ---: | ---: |
| r_0302, citrate to cis-aconitate | -1000 | 0 | 0 |
| r_0280, cis-aconitate to isocitrate | -1000 | 0 | 0 |
| r_4262, direct citrate to isocitrate | 0.772134 | 0.633850 | 0.078078 |
| r_0658, mitochondrial NAD-dependent IDH | 0 | 0.555773 | 0 |
| r_2131, mitochondrial NADP-dependent IDH | 0.078078 | 0.078078 | 0.078078 |

## Validation and reproduction

Across the 256 FVA endpoints, Coxeter-MFV and COBRApy differ by at most 7.7 × 10⁻⁵ mmol gDW⁻¹ h⁻¹, and `cobrapy_validation.json` records each difference. Fluxes very close to zero are numerical residuals and have no biological meaning. FBA, pFBA and CycleFreeFlux have 74, 71 and 70 active mapped reactions, counting a reaction as active when its absolute flux exceeds 10⁻⁶.

From the repository root:

```bash
node paper/yeast9/solver_comparison.mjs
python paper/yeast9/verify_solver_comparison.py
python paper/yeast9/compose_solver_figure.py
```

The JavaScript analysis reuses earlier FVA ranges only when the model hash, objective fraction and solver match. Delete `comparison.json` before running to recompute every FVA endpoint. The output records the hashes of the model, the starting map and the curated map.
