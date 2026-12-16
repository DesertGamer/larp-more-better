# Third-Party Notices & Upstream Attribution

This package and repository are distributed under the **GNU General Public License v3.0 or later** (`GPL-3.0-or-later`; see [`LICENSE`](LICENSE) and [`LICENSE.txt`](LICENSE.txt)). Redistributable third-party runtime DLLs and SDK notices remain under their respective makers' terms (see [`THIRD-PARTY.txt`](THIRD-PARTY.txt) and `bin/streamline/*.license.txt`).

**No proprietary title files, game executables, or copyrighted media assets are included in this repository or its release archives.** You must supply your own legally owned Xbox Series (GDK) title files.

---

## Core Build & Open-Source Runtime Contributors (`GPL-3.0-or-later`)

- **larp-more-better** (`GPL-3.0-or-later`) — Windows x64 Xbox Series (GDK) compatibility and translation runtime, D3D12 host layer, GFX10-to-DXIL shader translator, Desktop Launcher scripts, and runtime optimizations.
- **Upstream GPL-3.0-or-later Xbox Series compatibility-layer contributors** — foundational D3D12 host runtime, HLE modules, low-VRAM / low-RAM memory management, DirectStorage queue ordering, audio DSP, HDR tone-mapping pipeline, native input hooks, GDI prompt glyph rendering, shader-translator precision/water-reflection contributions, and community shader/stability fixes (including the `#90` column-partition fix by `moistman7`).
- **RenoDX** (`clshortfuse/renodx`, `MIT`) — RenoDRT tone-mapping methodology and HDR grading conventions.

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
- **x64 SEH Native-Call Guard** (`MIT`) — structured exception handling wrapper for native calls.
- **Rust Crate Dependencies** (`mimalloc`, `iced-x86`, `zlib-rs`, `windows`/`windows-sys`, etc.) — permissive open-source licenses (`MIT` / `Apache-2.0` / `Zlib`).
