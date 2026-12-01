# Reproducing the phenylalanine rescue of Zuñiga et al. (2020)

These scripts reproduce the phenylalanine rescue of Zuñiga et al. (2020) from the complete source models that the authors deposited in [CZLaboratory/SyntheticMicrobialCommunities](https://github.com/CZLaboratory/SyntheticMicrobialCommunities) at revision `5c53e44d56118e9ce2f197aa6c2a5ee25d63ee75`. That repository gave no license for redistribution at this revision, so the scripts do not include the files of the authors. Obtain them from the authors, and keep local model exports out of any distributed application.

## Scenarios

| Scenario | Source |
| --- | --- |
| Wild-type monoculture | `SingleM{4}` of `M-models.mat`, the unmodified *E. coli* iJO1366 model |
| Δ*pheA* monoculture | The same model and saved medium, with pheA (b2599) deleted through its gene rule |
| Δ*pheA* coculture | `modelCo2{2}` of `CM-modelsKO.mat`, iJO1366 with *S. elongatus* iJB785, with the same deletion of b2599 |

The MATLAB cell indices start at one. The deletion sets only PPNDH or PPNDH_D to [0, 0]. CHORM and CHORM_D stay active because their gene rule is b2599 or b2600.

Despite its file name, `CM-modelsKO.mat` does not contain a pheA knockout. In each deposited community it differs from `CM-models.mat` by the removal of five reactions, 4abutnt, EX_4abutn_[smp], EX_fald_[smp], faldAt and faldDt, and the remaining bounds are identical. This difference is in the original archive and was not made by these scripts.

No stoichiometry, nutrient bound, biomass definition or objective coefficient is changed. The community maximizes the sum of BIOMASS_Ec_iJO1366_core_53p95M_D and BOF_A given in the source, and no common growth rate or abundance constraint is added. The monoculture maximizes BIOMASS_Ec_iJO1366_core_53p95M.

The saved monoculture and coculture media differ. Their glucose uptake bounds are -1 and -0.1, and both allow a small citrate uptake of -0.02. The three growth rates therefore come from different media, and the coculture medium allows uptake of glucose and citrate.

## Python and COBRApy

The script was validated with Python 3.10.9 and the package versions in `requirements.txt`. It selects GLPK with a feasibility tolerance of 10⁻⁹ and checks each optimum with HiGHS through SciPy, using the original sparse matrix, objective vector and knockout bounds. From the repository root:

```powershell
python tools/zuniga/reproduce.py --source-dir path/to/SyntheticMicrobialCommunities --output-dir local-results/zuniga
```

The option `--export-local-models` also writes complete model JSON files for private local use, and `--community-file CM-models.mat` audits the other deposited community archive.

The output holds complete flux tables as CSV, scenario summaries, SHA-256 hashes of the inputs, checks of bounds, stoichiometry and gene associations, solver residuals and the comparison of the two archives. `validation.json` compares the growth rates of the mutant and the phenylalanine exchange with Supplementary Data 9. It also runs FVA at 100% of the community objective for the two biomass reactions, the two phenylalanine transfers, PPNDH_D and the closed external phenylalanine exchange. This separates the rescue, which every optimum requires, from intracellular fluxes with alternative optima.

The readable gene rule of PFL and PFL_D in the deposited files has an unmatched parenthesis. For that reaction the converter uses the valid indexed rule of the original files, keeps both expressions in the notes of the local JSON and records the change in the report. After import it checks the complete original rxnGeneMat, and no gene association is added or removed.

## MATLAB and the COBRA Toolbox

The script was validated with MATLAB R2021a (9.10.0.1602886) and the COBRA Toolbox at revision `eb4252a4b0237eb1c7911dfbafdd32e0442dc11e` with its GLPK interface. It deletes the gene with deleteModelGenes and the original indexed rules, checks that exactly one reaction is constrained, and calls optimizeCbModel without a secondary objective. It does not call savepath or change the installation. The COBRA Toolbox checkout on the test computer had local changes, including in its initializer, but its solver interface, optimizeCbModel and deleteModelGenes matched the recorded revision, and the script did not call the initializer.

```matlab
addpath('tools/zuniga');
reproduce_zuniga('path/to/SyntheticMicrobialCommunities', ...
                'local-results/zuniga-matlab', ...
                'path/to/cobratoolbox');
```

With a configured MATLAB and COBRA Toolbox installation, the same script runs from PowerShell.

```powershell
matlab -batch "addpath('tools/zuniga'); reproduce_zuniga('path/to/SyntheticMicrobialCommunities','local-results/zuniga-matlab');"
```

The script requires GLPK. Gurobi was installed on the test computer, but its license had expired, so it was not used. CPLEX was not used either, because no MATLAB or Python interface to it was configured.

## Coxeter-MFV calculation

`validate.mjs` solves the same scenarios with the importer and the WebAssembly solver of the web application, so it needs no other solver. It reads the original MAT files, checks their hashes, solves the three complete linear programs and writes only the numerical results, without exporting a model.

```powershell
node tools/zuniga/validate.mjs --source-dir path/to/SyntheticMicrobialCommunities --output-dir local-results/zuniga-js --python-results-dir local-results/zuniga --matlab-results-dir local-results/zuniga-matlab
```

The two options with the Python and MATLAB results are optional. With them, the script compares the source array hashes, model dimensions, gene counts, growth rates and objective values with those calculations. It also checks the complete mapping of identifiers, every stoichiometric coefficient, the bounds, the objective coefficients, the steady-state residuals and the direction of cross-feeding. The growth rates and phenylalanine transfer from the browser solver matched the published values within 10⁻⁸. The mass balance residual of the coculture was 1.92 × 10⁻¹¹, and the largest residual of the three scenarios was 3.05 × 10⁻⁸, in the wild-type monoculture. The feasibility of the complete flux vector and the agreement with the published values are checked separately.

Regression fixtures, written independently of the original model data, run with `node --test test/zuniga-core.test.mjs`.

## Results

| Scenario | *E. coli* biomass flux | *S. elongatus* biomass flux | Objective |
| --- | ---: | ---: | ---: |
| Wild-type monoculture | 0.0879717380111 | absent | 0.0879717380111 |
| Δ*pheA* monoculture | 0 | absent | 0 |
| Δ*pheA* coculture | 0.0775740479549 | 0.0348484100759 | 0.112422458031 |

In the mutant coculture, phenylalanine passes through PHELtex_A (-0.0143717559944, secretion into the shared medium) and PHEtex_D (0.0143717559944, uptake into *E. coli*). The external phenylalanine exchange EX_phe__L_[smp] stays closed, so no phenylalanine enters from outside the community.

The growth rates and the transfer in the mutant scenarios match Supplementary Data 9 within an absolute tolerance of 10⁻⁸. The objectives from GLPK in Python, HiGHS in SciPy and GLPK in MATLAB agree within 5 × 10⁻¹³. The largest steady-state residual was 1.49 × 10⁻¹² in MATLAB and 1.71 × 10⁻¹³ with GLPK in Python.

The wild-type calculation in the reference medium is a comparison added here, not a reproduction of a published growth rate. This stationary analysis of a gene deletion does not reproduce culture dynamics, spatial interactions or measured growth curves. Other intracellular fluxes can have alternative optima, so a single flux vector does not show that a pathway is uniquely active.

## Reference

Zuñiga,C., Li,T., Guarnieri,M.T., Jenkins,J.P., Li,C.T., Bingol,K., Kim,Y.M., Betenbaugh,M.J. and Zengler,K. (2020) Synthetic microbial communities of heterotrophs and phototrophs facilitate sustainable growth. Nat. Commun., 11, 3803. https://doi.org/10.1038/s41467-020-17612-8
