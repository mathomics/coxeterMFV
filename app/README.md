# Applications

Both applications open the same model, map and scenario files.

## Web application

[`coxeter_mfv.html`](coxeter_mfv.html) is the complete web application in one file of about 18 MB, with the bundled models and examples. It is the same application as the web server at https://mathomics.github.io/coxeterMFV/.

The file runs in current desktop and mobile browsers, and we tested it in Chromium and Firefox. Editing and solving run in the browser, and saved maps, models and scenarios are written as files to your computer. The Yeast9 and phenylalanine rescue examples download their models from the original sources and need internet access.

The file includes glpk.js and GNU GLPK and is therefore distributed under GPL-3.0.

## Windows application

[`coxeter-mfv.exe`](coxeter-mfv.exe) is a native application for 64-bit Windows, written in Rust. The bundled models are compiled into the program, so it needs no other files. It solves with HiGHS, or with Gurobi or CPLEX when they are installed on the computer, and runs flux variability analysis on all processor cores. Model and map files given on the command line open at start.

```powershell
coxeter-mfv.exe model.json map.json
coxeter-mfv.exe --solvers
coxeter-mfv.exe --help
```

The executable is unsigned, so Windows may warn about an unknown publisher. Its SHA-256 checksum is recorded in [`release-manifest.json`](../release-manifest.json). The licenses of its dependencies are in [`THIRD_PARTY_LICENSES.txt`](THIRD_PARTY_LICENSES.txt), and [`docs/BUILDING.md`](../docs/BUILDING.md) explains how to build it from source.
