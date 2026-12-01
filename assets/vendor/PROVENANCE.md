# assets/vendor

Third-party files, vendored so that the browser loads them without a bundler. `npm run vendor:glpk` regenerates them, and they are not edited by hand.

## glpk.js 5.0.0

| Item | Value |
| --- | --- |
| Source | npm `glpk.js@5.0.0` |
| Upstream | https://github.com/jvail/glpk.js.git |
| License | GPL-3.0, the license of GLPK (see `node_modules/glpk.js/LICENSE`) |
| `glpk.js` | Emscripten glue code of the direct build, SHA-256 af16e8e1639eec61…, with the patch below |
| `glpk.wasm` | GLPK compiled to WebAssembly, SHA-256 acf09a204bbed381…, unchanged |

### Patch

The published ESM export drops the arguments of the factory.

```js
var t=()=>r();export{t as default}
```

The module therefore cannot receive a `wasmBinary` fetched in advance. A browser needs it, because otherwise the glue code tries a synchronous fetch of the `.wasm` file and stops. The inner factory `r` already accepts these overrides, so the patch forwards them.

```js
var t=(...a)=>r(...a);export{t as default}
```

Nothing else changes, and `glpk.wasm` is copied byte for byte.

### License

The code of this project is under the MIT License, and GLPK is under GPL-3.0. GLPK is loaded as an optional solver, and `src/solver/simplex.js` is a complete fallback without dependencies, so the application also runs without these files. A build that bundles them is distributed under GPL-3.0.

`LICENSE` holds the full GPL text. [`source/README.md`](source/README.md) lists the matching upstream source archives, submodule revisions, checksums and build instructions. The WebAssembly file is identical to that of the npm 5.0.0 distribution.
