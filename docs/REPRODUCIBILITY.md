# Reproducibility

## Identify the version

[`release-manifest.json`](../release-manifest.json) records the source revision, a SHA-256 digest of the source and the SHA-256 checksums of both applications. From the repository root, the following command checks the local files against it.

```bash
node tools/release-manifest.mjs
```

## Run the checks

The checks require Node.js 20 or later. The browser checks require Node.js 22 or later and Chrome, Chromium or Edge, and `CHROME_PATH` sets the browser executable when it is not found. From the repository root:

```bash
npm ci
npm test
npm run validate
npm run build:standalone
npm run check:standalone
```

`npm ci` installs the exact versions in `package-lock.json`, including the GLPK solver that the tests use. Some tests skip when source files that are not distributed here are absent, so the test summary lists them as skipped, not passed.

`npm run check:standalone -- --file=app/coxeter_mfv.html` checks the distributed HTML file instead of a new build. `npm run check:browser` checks the application served from the source and needs `npm run serve` running in another terminal. `npm run check:sbml` checks exported SBML with the optional `python-libsbml` package and skips when that package is not installed. For the desktop application, `cargo test --locked --workspace --lib` in [`rust`](../rust) runs the library tests.

## Test case

`npm run validate` solves the five bundled teaching models and checks mass and charge balance where elemental formulas are available. A successful run reports a positive growth rate for each model, lists the reactions it cannot check and ends with `All 5 models validated`.

## Examples

| Example | Files | Expected result |
| --- | --- | --- |
| Yeast9 | Model and map in [`examples/yeast9-cytosol-mitochondria-peroxisome`](../examples/yeast9-cytosol-mitochondria-peroxisome) | Import the model, then the map. The map shows part of the model, and the optimum depends on the bounds and objective. |
| Phenylalanine rescue | Manifest of the source models, saved results and map | The source models are downloaded at run time. The example README gives the reference values and the tolerance. |
| Auxotrophic strains | Four strain models, medium, bounds, map and manifest | With the original medium and knockouts, the maximum community growth rate is 0.73599 h⁻¹, the value of the SteadyCom tutorial. The range search of the interface stops after 20 linear programs at 0.735 h⁻¹. |
| *D. vulgaris* and *M. maripaludis* | Joint and member models, medium, bounds, map and manifest | `test/stolyar.test.mjs` and `test/published-communities.test.mjs` check the imported models and their behavior. |
| Gut community | Nine member models, medium, bounds and map | The map shows part of the model. `test/steadycom-joint-adapter.test.mjs` checks the reconstruction of the community model. |

## Case studies of the article

The scripts, inputs and outputs behind each figure and check of the article are in [`paper`](../paper), whose README lists the script for each figure.
