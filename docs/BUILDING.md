# Building from source

The repository holds the complete source of both applications. The JavaScript web application in [`src`](../src) is the reference implementation. The desktop application in [`rust`](../rust) is a port that reads and writes the same files.

## Layout

| Folder | Contents |
| --- | --- |
| [`src`](../src) | Web application, with models and communities, map layout and editing, rendering, solvers, omics and the interface |
| [`assets`](../assets) | Stylesheets and the vendored GLPK solver |
| [`models`](../models) | Bundled teaching models, scenarios and published communities |
| [`test`](../test) | Tests of the web application |
| [`tools`](../tools) | Build, validation and model generation scripts |
| [`rust`](../rust) | Desktop application, one crate per part of the program |
| [`docs/gut9-map`](gut9-map) | Reference maps of the nine-species gut community used by the tests |

## Web application

The web application requires [Node.js](https://nodejs.org) 20 or later, and the browser checks require Node.js 22 or later. From the repository root:

```bash
npm ci
npm test
npm run validate
npm run serve
npm run build:standalone
```

`npm ci` installs the locked dependencies and `npm test` runs the tests. `npm run validate` solves the five bundled teaching models, and `npm run serve` serves the application from the source. `npm run build:standalone` writes the single HTML file `coxeter_mfv.html` at the repository root. The distributed copy is [`app/coxeter_mfv.html`](../app/coxeter_mfv.html).

## Desktop application

The desktop application requires [Rust](https://rustup.rs) 1.95 or later, and we built and tested this version with Rust 1.99.0. HiGHS is compiled from source, which needs CMake, a C++ compiler and libclang. On Windows, the Microsoft C++ Build Tools provide the compiler and `pip install cmake libclang` installs CMake and libclang. Set the `LIBCLANG_PATH` environment variable to the `clang/native` folder of that package.

```bash
cd rust
cargo build --locked --release -p coxeter-app
cargo test --locked --workspace --lib
```

The first command builds the application with the bundled models compiled in, and the second runs the library tests. `cargo run --release -p coxeter-app` builds and starts the application. [`rust/README.md`](../rust/README.md) describes the crates and the solvers.
