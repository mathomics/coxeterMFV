# Coxeter-MFV

Coxeter Multicell Flux Visualizer (Coxeter-MFV) is a web application for flux analysis on multicompartment maps of cells and microbial communities. Each organism is drawn as a cell with its compartments nested inside it, and transport reactions are drawn at the boundaries between compartments. In a community, the cells exchange metabolites through a shared medium. Flux balance analysis and related methods solve the complete model, and the solution is drawn on the map.

The web server is at https://mathomics.github.io/coxeterMFV/. It requires no login, registration or installation and sets no cookies. All calculations run in the browser, so models and results are not sent to a server. The [help page](https://mathomics.github.io/coxeterMFV/help.html) describes the interface, the analyses and how to read a solved map.

<table>
<tr>
<td width="50%"><img src="docs/images/app-community-light.png" alt="A community of four species after FBA in the Coxeter-MFV web application"></td>
<td width="50%"><img src="docs/images/app-yeast9-dark.png" alt="The Yeast9 map in the Coxeter-MFV Windows application"></td>
</tr>
<tr>
<td><sub>A community of four species in the web application after FBA. Each cell shows its growth rate, and line color shows flux.</sub></td>
<td><sub>The Yeast9 map of the cytoplasm, mitochondrion and peroxisome, with 135 reactions, in the Windows application.</sub></td>
</tr>
</table>

## Inputs and analyses

Coxeter-MFV imports models in SBML Level 3 with the FBC package, in COBRA JSON and in the MATLAB and Excel formats of the COBRA Toolbox. Several models form a community, with one cell per model. Maps, flux data and gene expression data can be imported with a model.

The analyses are FBA, parsimonious FBA (pFBA), loopless FBA, CycleFreeFlux, flux variability analysis (FVA), pFVA, SteadyCom for communities and GIMME for expression data. Maps are exported as SVG or PNG, fluxes as CSV, models as SBML or COBRA JSON, and each analysis as a reproducibility bundle with a methods report.

Reactions and primary and secondary metabolite nodes follow the map conventions of Escher (King et al. 2015).

## Running Coxeter-MFV

The web server needs only a current browser. We tested it in Chromium and Firefox.

[`app/coxeter_mfv.html`](app/coxeter_mfv.html) is the same application as a single HTML file of about 18 MB. Download it and open it in a browser. It runs offline, except for the Yeast9 and phenylalanine rescue examples, which download their models from the original sources.

[`app/coxeter-mfv.exe`](app/coxeter-mfv.exe) is a Windows version written in Rust. It reads the same model and map files and solves with HiGHS, or with Gurobi or CPLEX when they are installed. [`app/README.md`](app/README.md) describes both applications.

The container definition serves the single HTML file on any operating system with Docker or Podman. From the repository root:

```bash
docker build -t coxeter-mfv .
docker run --rm -p 127.0.0.1:8080:8080 coxeter-mfv
```

Then open http://127.0.0.1:8080 in a browser.

[`docs/BUILDING.md`](docs/BUILDING.md) explains how to build both applications from source.

## Examples

The [`examples`](examples) folder holds the model and map files of five published studies. Each example also opens from the scenario list of both applications.

| Example | Content | Source |
| --- | --- | --- |
| [Yeast9 compartments](examples/yeast9-cytosol-mitochondria-peroxisome) | One *S. cerevisiae* cell with six nested compartments and 135 reactions drawn over the genome-scale model | Zhang et al. (2024) |
| [Phenylalanine rescue](examples/zuniga-2020-phea-rescue) | *S. elongatus* supplies phenylalanine to an *E. coli* Δ*pheA* mutant, with the authors' original models | Zuñiga et al. (2020) |
| [Four auxotrophic *E. coli* strains](examples/steadycom-ecoli-auxotrophs) | Amino acid cross-feeding solved with SteadyCom | Chan et al. (2017) |
| [*D. vulgaris* and *M. maripaludis*](examples/stolyar-2007-syntrophy) | Syntrophic growth on lactate through the transfer of hydrogen and formate | Stolyar et al. (2007) |
| [Nine-species gut community](examples/steadycom-gut-nine) | A community model of 11009 reactions with a map of 1171 reactions in nine cells | Chan et al. (2017) |

## Case studies of the article

The [`paper`](paper) folder holds the scripts, models, solutions and figures of the three case studies in the article (Yeast9, phenylalanine rescue and auxotrophic strains). Its README lists the script behind each figure and each check.

## Validation

[`docs/VALIDATION.md`](docs/VALIDATION.md) records the checks run on this version, and [`docs/REPRODUCIBILITY.md`](docs/REPRODUCIBILITY.md) explains how to repeat them. [`release-manifest.json`](release-manifest.json) records the source revision and the SHA-256 checksums of both applications, and `node tools/release-manifest.mjs` checks the local files against it.

## Repository contents

| Folder | Contents |
| --- | --- |
| [`app`](app) | The single HTML file and the Windows application |
| [`src`](src), [`assets`](assets) | Source of the web application |
| [`rust`](rust) | Source of the desktop application |
| [`models`](models) | Bundled models, maps and scenarios |
| [`test`](test) | Tests of the web application |
| [`tools`](tools) | Build, validation and model generation scripts |
| [`examples`](examples) | Models and maps of the examples |
| [`paper`](paper) | Scripts, results and figures of the article |
| [`data`](data) | Original source data and its provenance |
| [`docs`](docs) | Building, reproducibility and validation |
| [`site`](site) | Home page and help page of the web server |
| [`LICENSES`](LICENSES) | License texts of third-party components |

## License

The source code is released under the [MIT License](LICENSE). The single HTML file includes glpk.js and GNU GLPK and is therefore distributed under GPL-3.0. The Windows application includes HiGHS, which is released under the MIT License. Gurobi and CPLEX are not distributed, and the Windows application loads them from the user's own installation. Models and data keep the licenses of their original authors, which [`data/README.md`](data/README.md) lists. [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) indexes the third-party notices.

## Citation

Cite Coxeter-MFV with the metadata in [`CITATION.cff`](CITATION.cff) and the version or commit you used. The article reference will be added when it is published. When you use an example, also cite the work it comes from.

## References

- Chan,S.H.J., Simons,M.N. and Maranas,C.D. (2017) SteadyCom: predicting microbial abundances while ensuring community stability. PLoS Comput. Biol., 13, e1005539. https://doi.org/10.1371/journal.pcbi.1005539
- King,Z.A., Dräger,A., Ebrahim,A., Sonnenschein,N., Lewis,N.E. and Palsson,B.O. (2015) Escher: a web application for building, sharing, and embedding data-rich visualizations of biological pathways. PLoS Comput. Biol., 11, e1004321. https://doi.org/10.1371/journal.pcbi.1004321
- Stolyar,S., Van Dien,S., Hillesland,K.L., Pinel,N., Lie,T.J., Leigh,J.A. and Stahl,D.A. (2007) Metabolic modeling of a mutualistic microbial community. Mol. Syst. Biol., 3, 92. https://doi.org/10.1038/msb4100131
- Zhang,C., Sánchez,B.J., Li,F., Eiden,C.W.Q., Scott,W.T., Liebal,U.W., Blank,L.M., Mengers,H.G., Anton,M., Rangel,A.T. et al. (2024) Yeast9: a consensus genome-scale metabolic model for *S. cerevisiae* curated by the community. Mol. Syst. Biol., 20, 1134-1150. https://doi.org/10.1038/s44320-024-00060-7
- Zuñiga,C., Li,T., Guarnieri,M.T., Jenkins,J.P., Li,C.T., Bingol,K., Kim,Y.M., Betenbaugh,M.J. and Zengler,K. (2020) Synthetic microbial communities of heterotrophs and phototrophs facilitate sustainable growth. Nat. Commun., 11, 3803. https://doi.org/10.1038/s41467-020-17612-8
