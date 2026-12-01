# Validation record

This record covers the version promoted on 18 November 2026 from commit `87a4606285bd4ba130f588afec32979e7b6ffa7c` of the development repository. Rows marked *4 November* were run on an earlier version and were not repeated. [`release-manifest.json`](../release-manifest.json) records the digest of the source and the checksums of the distributed applications.

## Checks

| Check | Result |
| --- | --- |
| `npm test` | 1221 tests, of which 1207 passed, 14 were skipped and none failed. The skipped tests need input files that are not in this repository. |
| `npm run validate` | The five bundled teaching models passed the solver and balance checks. Reactions with photons, which have no elemental formula, were reported as unchecked. |
| `cargo test --locked --workspace --lib` | The 495 library tests of the nine crates passed, and none failed. |
| `npm run check:browser` | The 207 checks of the browser test harness passed in Chromium 156 on the application served by `npm run serve`. |
| Standalone build and `npm run check:standalone` | The 11 checks passed in Chromium 156. The HTML file opened from a local file, solved with the embedded GLPK, showed the published communities, offered the complete models for download and kept the selected community when returning to the map. |
| Offline use and phone width | With the network switched off, the HTML file opened from a local file, solved the *E. coli* example with pFBA and the community of four auxotrophic strains with SteadyCom, and made no network requests. At a phone width of 390 px the page did not scroll sideways. The Yeast9 and phenylalanine rescue examples download their models from the original sources and need a connection. |
| Firefox | Firefox 160 opened the HTML file from a local file, solved a bundled community, ran pFBA and FVA on *E. coli* and found the maximum growth rate of the four auxotrophic strains, 0.735 h⁻¹, after 20 linear programs. |
| Case studies | Yeast9 grew at 0.081 h⁻¹, with total absolute fluxes of 387104 (FBA), 100.8 (pFBA) and 107.8 (CycleFreeFlux) mmol gDW⁻¹ h⁻¹. In the phenylalanine rescue, wild-type *E. coli* grew at 0.088 h⁻¹. In coculture, the Δ*pheA* mutant grew at 0.078 h⁻¹ and *S. elongatus* at 0.035 h⁻¹, and 0.014 mmol gDW⁻¹ h⁻¹ of phenylalanine passed from *S. elongatus* to *E. coli*. The maximum growth rate of the four auxotrophic strains was 0.735 h⁻¹ after 20 linear programs. |
| Model import and export | `e_coli_core` in SBML, COBRA JSON and MAT, a COBRA Toolbox Excel model, CarveMe compartment identifiers, iJO1366 and yeast-GEM 9.1.1 were imported and solved. A broken file was refused with a message, and the open model was kept. SVG, PNG, CSV, model JSON, SBML, merged model JSON, map JSON and a reproducibility bundle were exported. The exported SBML reopened with the same growth rate, and the bundle replayed with no flux difference. |
| Web server and container command | The site, assembled as `.github/workflows/pages.yml` assembles it, opened every example link of its home page and solved the bundled examples. The HTML file served by `python -m http.server`, the command that the `Dockerfile` runs, did the same. |
| GitHub Actions | On 18 November 2026, at commit `76e881a` of this repository with the same application files, `npm test`, `npm run validate`, the manifest check and the standalone build passed on Ubuntu with Node.js 20 and 24. `npm run check:standalone` passed in Google Chrome on the new build and on the distributed file. The library tests passed on Windows. The container image was built, and the HTML file it served matched `app/coxeter_mfv.html` byte for byte. |
| Windows release build | Built from the promoted source for 64-bit Windows with the bundled models, a static MSVC C runtime and the release provenance variables. |
| `coxeter-mfv.exe --check-solvers` | All checks passed on HiGHS 1.15.0, including LP statuses, duals, warm start, interruption, MILP, FBA, pFBA, FVA and loopless FBA. Gurobi and CPLEX were not available for testing. |
| Desktop rendering | Offscreen screenshots of the bundled communities at 1400 × 900 pixels rendered and were inspected. |
| `npm run check:sbml` | *4 November.* libSBML checked 20 exported SBML files and found no errors. It reported 48414 warnings, among them units and initial quantity warnings, so the files are not free of warnings. |
| Citation metadata | *4 November.* `CITATION.cff` passed validation against the CFF 1.2.0 JSON schema. |
| Dependency notices | *4 November*, with the same `Cargo.lock`. License texts were collected for the 288 packages of the locked dependency graph, with pinned upstream copies for packages whose registry archives omit them. |

## Environment

Apart from the GitHub Actions run, the checks ran on Windows 11 with Node.js 24.14.1, Rust 1.99.0, Chromium 156.0.8078.4 and Firefox 160.0.1. macOS, Windows 10 and physical phones were not tested. Docker and Podman were not available on that computer, so only GitHub Actions built the container image.
