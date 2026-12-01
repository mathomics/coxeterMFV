# GLPK corresponding source

The web application includes `glpk.js@5.0.0` and its GNU GLPK WebAssembly binary. These archives hold the matching upstream source, including the submodule that the automatic source archive of GitHub omits.

| Archive | Upstream revision | SHA-256 |
| --- | --- | --- |
| `glpk.js-5.0.0.tar.gz` | `80e1ff5bd80b588bc233a4427b0687128146c8d0`, the `gitHead` of npm `glpk.js@5.0.0` | `c9181a09422bc2e46283f1563f4cb06c9a6ce0ceca27eaecd7e84ffa1979fecf` |
| `glpk-4945cf1.tar.gz` | GLPK submodule `4945cf1cb8e860b24d8b79a8a258c2d214945d10` | `a667028edb376ffb6d9a862174247957430307e76aa55534c551b0530953c862` |

To rebuild upstream, extract the first archive, place the contents of the second in its `src/glpk/` folder, and follow the README, Makefile, Dockerfile and package scripts of the archive. The upstream build uses Emscripten 4.0.3 and the locked npm dependencies. [`../PROVENANCE.md`](../PROVENANCE.md) and [`../../../tools/vendor-glpk.mjs`](../../../tools/vendor-glpk.mjs) give the source and build of the patch to the wrapper.

The packaged WebAssembly file is identical to that of the npm 5.0.0 distribution. The vendored JavaScript forwards the factory arguments as the provenance file describes. The standalone builder embeds these files and changes how the modules load in the single HTML file.

The full text of GPL version 3 is in `../LICENSE` and in `LICENSES/GPL-3.0.txt` at the repository root. Distribute the corresponding source, the project source and the licenses with any download of an application that contains GPL code.

- [glpk.js source revision](https://github.com/jvail/glpk.js/tree/80e1ff5bd80b588bc233a4427b0687128146c8d0)
- [GLPK source revision](https://salsa.debian.org/science-team/glpk/-/tree/4945cf1cb8e860b24d8b79a8a258c2d214945d10)
