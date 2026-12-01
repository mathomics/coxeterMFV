# Third-party notices

The MIT License of this repository covers the source of Coxeter-MFV. It does not cover third-party software, models or data.

## Web application

`app/coxeter_mfv.html` includes glpk.js 5.0.0 and GNU GLPK, so the file is distributed under GPL-3.0, while the source of Coxeter-MFV remains under the MIT License. The GPL text is in [`LICENSES/GPL-3.0.txt`](LICENSES/GPL-3.0.txt) and is also embedded in the HTML file.

[`assets/vendor/PROVENANCE.md`](assets/vendor/PROVENANCE.md) documents the patch to the glpk.js factory and the origin of each vendored file. [`assets/vendor/source`](assets/vendor/source/README.md) holds the matching source archives of glpk.js and GLPK with their revisions, checksums and build instructions. The wrapper and the standalone build scripts are part of the source in this repository.

`package-lock.json` records the npm dependency graph, including the MIT and Zlib terms of pako. The npm packages are installed for building and testing, and the HTML file embeds only the glpk.js factory and its WebAssembly file.

## Windows application

The Windows application includes HiGHS, whose MIT License is in [`LICENSES/HiGHS-MIT.txt`](LICENSES/HiGHS-MIT.txt). `rust/Cargo.lock` records the Rust dependency graph. [`app/THIRD_PARTY_LICENSES.txt`](app/THIRD_PARTY_LICENSES.txt) holds the license texts and sources of these dependencies, including those used only for building or for other platforms, and [`LICENSES/native`](LICENSES/native) holds the license files collected from upstream. `python tools/native-licenses.py` regenerates these notices after a change to the lockfile. Distribute them with the executable whenever it is distributed apart from this repository.

Gurobi and CPLEX are optional and are loaded from the user's own installation. This repository distributes neither their software nor their licenses, and the license and size limits of the installed solver apply.

## Models and data

[`data/README.md`](data/README.md) and the README of each example give the source, changes and known terms of each dataset. A citation gives attribution but does not grant the right to redistribute a model. The MATLAB models of Zuñiga et al. (2020) are not redistributed. The applications download them from a fixed revision of the repository of the authors and check their SHA-256 checksums.

## Upstream sources

- [glpk.js](https://github.com/jvail/glpk.js)
- [GNU GLPK](https://www.gnu.org/software/glpk/)
- [HiGHS](https://github.com/ERGO-Code/HiGHS)
- [GNU GPL version 3](https://www.gnu.org/licenses/gpl-3.0.html)
