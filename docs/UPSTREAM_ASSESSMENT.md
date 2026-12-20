# Upstream technical assessment

Reviewed upstream: [Nycolazs/ProjectDodo](https://github.com/Nycolazs/ProjectDodo). This is a source-level feasibility assessment, not a claim that a browser port has been built.

## What upstream actually is

Project Dodo describes itself as a native PC port built by static recompilation. It recompiles the Switch AArch64 game modules into C++ for host targets, implements system services, and translates the game's NVN graphics calls to Vulkan. It requires a user-prepared game folder and does not distribute game data.

## Browser-port implications

| Existing native assumption | Browser-side work required |
| --- | --- |
| Host-compiled native C++ output | Generate/build a WebAssembly target; audit pointer width, atomics, exceptions, generated code, and toolchain assumptions |
| Vulkan graphics bridge | Implement a real WebGPU backend or a carefully evaluated translation strategy; Vulkan calls cannot simply be renamed |
| SDL3 desktop platform | Replace window/surface, input, audio, timing, and lifecycle integration with browser APIs |
| Native filesystem and paths | Design a browser-compatible user-data import and persistence layer with quota and permission handling |
| Native threading | Decide between single-threaded WASM and threaded WASM; the latter commonly requires cross-origin isolation headers |

## Important constraint

A standalone HTML file is useful for a launcher or diagnostics, but it is unlikely to be sufficient for a performant full port. A production browser build will probably need a hosted origin with correct COOP/COEP headers if it uses shared-memory WASM threads, plus generated WASM and supporting assets. Whether those assets can be bundled into a single HTML file without unacceptable size or performance costs remains an open question.

## Licensing

The upstream repository's LICENSE file identifies the project as MIT-licensed and includes copyright notices for SuperMarioWonderRecomp and ACNHRecomp contributors. Any code copied or adapted from upstream must preserve the applicable copyright and license notices. Third-party components may have separate licenses; audit each dependency before reuse.

## What is not established

- No upstream WebAssembly target was found in the inspected build configuration.
- No WebGPU backend was identified in the inspected runtime graphics path.
- Native performance figures do not predict Chromebook browser performance.
- A passing browser capability probe does not establish that the recompiled game can boot.

## References

- [Project Dodo repository and README](https://github.com/Nycolazs/ProjectDodo)
- [Project Dodo build configuration](https://github.com/Nycolazs/ProjectDodo/blob/main/CMakeLists.txt)
- [Project Dodo Vulkan bridge](https://github.com/Nycolazs/ProjectDodo/blob/main/runtime/src/vk_bridge.cpp)
- [Project Dodo SDL platform layer](https://github.com/Nycolazs/ProjectDodo/blob/main/runtime/src/platform_sdl.cpp)
- [Project Dodo recompiler CMake configuration](https://github.com/Nycolazs/ProjectDodo/blob/main/prepare/recomp/recomp.cmake)
- [Project Dodo license](https://github.com/Nycolazs/ProjectDodo/blob/main/LICENSE)