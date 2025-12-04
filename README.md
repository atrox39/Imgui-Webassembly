# ImGui Web Demo

A minimal Dear ImGui sample compiled to WebAssembly with Emscripten and rendered in the browser via WebGL 2. The project builds a single `imgui.js` bundle that is loaded by `public/index.html`.

## Prerequisites

- [Emscripten SDK](https://emscripten.org/docs/getting_started/downloads.html) installed and activated (`emsdk_env` loaded in the current shell).
- Dear ImGui sources checked out adjacent to this project at `../imgui` (required by the Makefile include paths).
- `make` available in your environment. On Windows, use the MSYS2 tools that ship with the Emscripten SDK or another POSIX-compatible `make`.

## Building

From the repository root, run:

```sh
# Ensure the Emscripten environment is active first
emmake make
```

This compiles the C++ sources in `main.cpp` and the ImGui backends into `public/imgui.js`. Static assets inside `data/` are embedded into the output via `--preload-file`.

To clean the build artifacts:

```sh
emmake make clean
```

## Running Locally

The generated files in `public/` need to be served over HTTP. Any static file server will work; for example, with Python 3:

```sh
cd public
python -m http.server 8000
```

Then navigate to `http://localhost:8000/` and interact with the ImGui demo.

## Project Layout

- `main.cpp` – application entry point configuring Dear ImGui and rendering frames.
- `Makefile` – build script targeting WebAssembly via `emcc`.
- `public/index.html` – hosts the canvas and loads the generated `imgui.js` module.
- `data/` – static assets bundled into the application (example `test.txt`).
- `build/` – placeholder for intermediary artifacts or editor tooling (currently unused).

## Customization Tips

- Modify `main.cpp` to add your own ImGui widgets or application logic.
- Update `data/` with additional assets; they will be available in the virtual filesystem at runtime.
- Adjust compiler flags (optimization level, WebGL version, etc.) inside the `Makefile` to suit your project.
