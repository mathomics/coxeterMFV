# Coxeter-MFV desktop application

A native port of Coxeter-MFV written in Rust. It draws the map on the GPU and solves with HiGHS, or with Gurobi or CPLEX when they are installed on the computer. It reads and writes the same maps, models and scenarios as the web application, whose JavaScript source in [`../src`](../src) is the specification. The source uses libraries for Linux, Windows and macOS, and this version was built and tested on Windows.

## Prebuilt application

The Windows build is [`../app/coxeter-mfv.exe`](../app/coxeter-mfv.exe). The bundled models are compiled into it, so it runs without Rust. [`../release-manifest.json`](../release-manifest.json) records its source revision and checksum.

On Linux, `./tools/build-windows-exe.sh` builds the Windows executable with MinGW-w64, which `sudo apt install mingw-w64` installs. On Windows, `cargo build --release -p coxeter-app` writes `target/release/coxeter.exe`.

## Build and run

Building requires Rust 1.95 or later (`rustup`, stable channel), and the HiGHS solver requires CMake, a C++ compiler and libclang. We built and tested this version with Rust 1.99.0.

```bash
cd rust
cargo run --release -p coxeter-app
```

## Crates

| Crate | Content | JavaScript source |
| --- | --- | --- |
| `coxeter-core` | Models, communities, compartments, labels, map data, geometry and numerics that match JavaScript | `src/core/*`, `src/layout/geometry.js`, `src/map/boundaries.js`, `src/map/metabolite-label.js` |
| `coxeter-io` | Reading and writing SBML, JSON, MAT and XLSX, flux data files, model editing, provenance and reproducibility | `src/core/sbml*.js`, `model-import.js`, `flux-data.js`, `model-edit.js`, `provenance.js`, `reproducibility.js`, `xlsx.js`, `src/import/mat5.js` |
| `coxeter-solver` | FBA, pFBA, loopless FBA, parallel FVA, duals and SteadyCom on HiGHS, Gurobi or CPLEX | `src/solver/*`, `src/core/steadycom.js`, `src/communities/steadycom-*.js` |
| `coxeter-map` | Automatic layout, reaction placement, map editing, history, reconciliation and map documents | `src/layout/*`, `src/map/*` |
| `coxeter-render` | SVG of the map, styles, flux colors, cross-feeding routes, and SVG and PNG export | `src/render/*` |
| `coxeter-analysis` | Published communities, omics overlays, GIMME and the cross-feeding explorer | `src/communities/*`, `src/omics/*`, `src/analysis/*` |
| `coxeter-state` | The state of the application and every action on it, without a graphical interface | `src/ui/store.js` |
| `coxeter-canvas` | The map widget, with painting, camera, selection and gestures | `src/ui/app.js`, `src/ui/camera-zoom.js`, `src/ui/wheel-navigation.js` |
| `coxeter-app` | The application window, panels and menus | `src/ui/*`, `index.html` |

## Solvers

HiGHS is built in and is the default. Gurobi 9.0 or later and CPLEX 12.6 or later are loaded at run time from the installation on the computer, under its own license, and no part of them is linked into the program or distributed with it. The program looks for their libraries where the installers put them, in `GUROBI_HOME`, `CPLEX_STUDIO_BINARIES*` and `CPLEX_STUDIO_DIR*`, on the search path, and then in `C:\gurobi*`, `C:\Program Files\IBM\ILOG\CPLEX_Studio*`, `/opt/gurobi*`, `/opt/ibm/ILOG/CPLEX_Studio*`, `/Library/gurobi*` and `/Applications/CPLEX_Studio*`. **Simulate › Simulation settings › Solver** selects the solver and remembers the choice, and **Locate Gurobi…** and **Locate CPLEX…** point to a library installed elsewhere. The program opens the library and checks its license in the background the first time that page opens.

Every analysis runs on the selected solver, including FBA, pFBA, FVA, loopless FBA, SteadyCom and GIMME. The results, the methods text and the reproducibility bundles name the solver and its version, and a bundle replayed on another solver reports the change. When the optimum is not unique, two solvers can return different fluxes for the same objective value. CPLEX Community Edition allows 1000 variables and 1000 constraints, and the Gurobi license installed with `pip install gurobipy` allows 2000 of each. The program recognizes these licenses and refuses larger problems with a message that gives the reason.

```bash
coxeter --solvers          # list the solvers found on this computer
coxeter --check-solvers    # solve test problems with known answers on each solver
coxeter --solver gurobi    # start with Gurobi (or highs, cplex)
```
