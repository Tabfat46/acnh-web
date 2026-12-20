# ACNH Web

A research and engineering effort to bring **Animal Crossing: New Horizons** to the browser, with Chromebook-class hardware as a primary target.

> **Status: early feasibility work. This is not a playable port yet.** No game code, assets, keys, firmware, or copyrighted game data are included here.

## Why this is hard

The closest upstream project, [Project Dodo](https://github.com/Nycolazs/ProjectDodo), is a native PC recompilation of New Horizons. Its current runtime targets native CPU architectures and translates the game's NVN graphics interface to Vulkan. A browser target needs several major pieces that do not currently exist upstream:

- A WebAssembly-compatible build of the recompiled game code and its runtime.
- A browser graphics backend, most plausibly WebGPU, replacing the native Vulkan path.
- Browser implementations for platform services, input, audio, timing, storage, and file access.
- A build pipeline that consumes only game data prepared by the user from a legally owned copy, without distributing any of it.

This repository will first establish browser capability and compatibility checks, then progressively tackle a real runtime port if the upstream architecture and browser constraints make that viable.

## Current repository contents

- `index.html` — standalone browser capability probe. It checks WebGPU, WebAssembly, storage, gamepad input, and basic browser requirements. It does **not** emulate or run the game.
- `docs/ROADMAP.md` — engineering stages and known blockers.

## Run

Open `index.html` in a modern browser. For WebGPU, use a secure context (`https://` or `http://localhost`) and a browser/GPU combination that supports it. Opening a local file may cause WebGPU to be unavailable depending on browser policy.

## Legal and project boundaries

- This project does not provide game files, decryption keys, firmware, or Nintendo services.
- Do not commit game dumps, extracted game assets, generated game code, shader binaries, or other copyrighted game data.
- Any eventual runtime must require the user to supply their own legally obtained game data locally.
- This is an unofficial, non-commercial fan engineering project and is not affiliated with Nintendo.

## Upstream

The main technical reference is [Project Dodo](https://github.com/Nycolazs/ProjectDodo). Its README and source code describe the current native recompilation pipeline. This project is not a fork and does not claim upstream compatibility.