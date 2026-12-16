# Third-Party Notices & Upstream Attribution

This package and repository are distributed under the **GNU General Public License v3.0 or later** (`GPL-3.0-or-later`; see [`LICENSE`](LICENSE) and [`LICENSE.txt`](LICENSE.txt)). Redistributable third-party runtime DLLs and SDK notices remain under their respective publishers' terms (see [`THIRD-PARTY.txt`](THIRD-PARTY.txt) and `bin/streamline/*.license.txt`).

**No game or proprietary title files are included in this repository or its release archives.** You must supply your own Xbox Series (GDK) executable.

---

## Core Runtime & Upstream Lineage (`GPL-3.0-or-later`)

- **Upstream Xbox Series Compatibility Runtime & Community Contributors (`GPL-3.0-or-later`)** — Based on prior GPL-3.0-or-later Xbox Series compatibility-layer, D3D12 host runtime, HLE module, GFX10-to-DXIL shader-translator, and Windows launcher open-source works and community contributors. Incorporated GPL-3.0-or-later community contributions cover low-VRAM/low-RAM memory management (tiled alias pooling, compact texture heaps, upload caps, hybrid CPU thread placement), stale aliased render-target refresh fixes, ray-tracing and HDR tone-mapping shaders, Opus/XMA2 audio DSP improvements, DRED diagnostics, NVIDIA shader-heap profile tooling, motion-vector frame generation, native mouse/keyboard input handling, DirectStorage queue handling, and runtime stability fixes.
- **RenoDX** (`https://github.com/clshortfuse/renodx`, `MIT`) — RenoDRT tone-mapping methodology and HDR grading conventions.

---

## Bundled Third-Party Runtime Libraries

Each redistributable binary below is the unmodified publisher file; full license details are in [`THIRD-PARTY.txt`](THIRD-PARTY.txt) and `bin/streamline/*.license.txt`:

- **Microsoft DirectX 12 Agility SDK 1.620.2** (`bin/D3D12/D3D12Core.dll`, `bin/D3D12/d3d12SDKLayers.dll`) — Microsoft Agility SDK License.
- **Microsoft Visual C++ Redistributable 14.50** (`bin/msvcp140.dll`, `bin/vcruntime140.dll`, `bin/vcruntime140_1.dll`) — Microsoft Software License Terms for Visual Studio (distributable code).
- **NVIDIA DLSS 310.9.16** (`bin/dlss/nvngx_dlss.dll`, `nvngx_dlssd.dll`, `nvngx_dlssg.dll`) — NVIDIA DLSS SDK License (`bin/streamline/nvngx_dlss.license.txt`).
- **NVIDIA Streamline SDK 2.14.16 & Reflex** (`bin/streamline/sl.*.dll`, `nvngx_dlss.dll`, `nvngx_dlssg.dll`) — NVIDIA Streamline & Reflex Licenses (`bin/streamline/license.txt`, `reflex.license.txt`, `nis.license.txt`).
- **AMD FidelityFX SDK** (`bin/fsr/amd_fidelityfx_*_dx12.dll`, loader 2.3, upscaler 4.1.2, frame generation 4.0.2) — `MIT` License.
- **SDL 3.4.20** (`bin/SDL3.dll`) — `zlib` License.

---

## Statically Built & Adapted Open-Source Components

Built into `bin/larp.exe` and `bin/larp-znver5.exe` under their respective open-source licenses:

- **Xiph.Org `libopus` 1.5.2** (`BSD-3-Clause`) — Opus audio decoding.
- **Eric Biggers `libdeflate` 1.27** (`MIT`) — zlib decompression.
- **AMD D3D12 Memory Allocator (`d3d12ma`)** (`MIT`) — D3D12 GPU memory allocation.
- **NVIDIA Image Scaling SDK v1.0.3 (`NIS`)** (`MIT`) — image scaling shaders.
- **AMD `addrlib`** (Mesa `src/amd/addrlib`, `MIT`) — RDNA2/GFX10.3 tiled texture addressing.
- **Valve / Mesa ACO Opcode Tables** (`MIT`) — GFX10 opcode definitions.
- **FFmpeg `wmapro` Decoder** (`LGPL-2.1-or-later`, incorporated under `GPL-3.0-or-later`) — XMA2 audio frame decoding.
- **Rust Crate Dependencies** (`mimalloc`, `iced-x86`, `zlib-rs`, `windows`/`windows-sys`, etc.) — permissive open-source licenses (`MIT` / `Apache-2.0` / `Zlib`).
