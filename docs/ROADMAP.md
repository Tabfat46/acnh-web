# Engineering roadmap

## Stage 0 — feasibility and browser baseline

- [x] Create a dependency-free browser capability probe.
- [ ] Record real Chromebook model, ChromeOS version, CPU, RAM, and GPU from target hardware.
- [ ] Measure WebGPU adapter availability and sustained browser graphics performance on target hardware.
- [ ] Decide whether the first target is ChromeOS stable only or a wider Chromium/Firefox matrix.

## Stage 1 — understand and isolate the upstream runtime

- [ ] Pin a specific Project Dodo upstream revision and record its license and third-party dependency obligations.
- [ ] Map generated game code, recompiler output, runtime platform layer, graphics bridge, audio, services, and asset-loading boundaries.
- [ ] Identify which source files can be compiled to WASM without invasive changes.
- [ ] Establish a reproducible native baseline before attempting browser changes.

## Stage 2 — WebAssembly runtime spike

- [ ] Build a minimal upstream runtime component with Emscripten or another suitable WASM toolchain, without game data.
- [ ] Replace or abstract native threading, filesystem, timing, and platform assumptions.
- [ ] Verify memory model, 64-bit pointer assumptions, exception handling, and generated-code compatibility.
- [ ] Keep all user game data out of this repository and CI artifacts.

## Stage 3 — browser platform and graphics

- [ ] Design a WebGPU backend for the NVN-to-Vulkan translation layer; this is not a trivial API rename.
- [ ] Implement browser input, audio, window/surface, timing, and persistence adapters.
- [ ] Handle browser lifecycle, tab suspension, context/device loss, and memory limits.
- [ ] Test with synthetic graphics workloads before loading any game data.

## Stage 4 — private user-data integration

- [ ] Define a local-only import contract for user-prepared game data.
- [ ] Verify no game assets, keys, firmware, generated game code, or shader binaries enter Git or hosted builds.
- [ ] Confirm that browser storage and file access can support the game's asset layout and save behavior.

## Stage 5 — performance and validation

- [ ] Profile CPU, GPU, memory, load time, thermal behavior, and frame pacing on the target Chromebook.
- [ ] Establish minimum viable performance criteria before claiming compatibility.
- [ ] Run three independent review passes: architecture/security, correctness/build, and target-device/performance.

## Current blockers

1. Project Dodo's documented supported runtime targets are native desktop/mobile platforms, not WebAssembly.
2. The graphics bridge is Vulkan-based; a WebGPU implementation is a substantial engineering project.
3. Browser isolation headers are required for common threaded-WASM configurations, so a raw standalone HTML file may not be sufficient for a performant final build.
4. The upstream project requires a user-prepared game folder; this repository must never contain that content.

## Definition of done

A successful compile is not a playable port. Completion requires a clean browser build, successful loading of user-supplied local game data, working gameplay/input/audio/save behavior, and repeated tests on the target Chromebook with measured performance.