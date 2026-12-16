# larp-more-better

A general-purpose **Windows x64 compatibility and translation runtime for Xbox Series (GDK) executables**.

[Releases](https://github.com/larp-more-better/larp-more-better/releases) | [License (GPL-3.0-or-later)](LICENSE) | [Third-Party Notices](THIRD-PARTY.md)

**No game or proprietary title files are included in this repository or its release packages.** You must supply your own Xbox Series (GDK) executable.

This build targets Windows x64 users with ray-tracing stability improvements on AMD and NVIDIA GPUs, reduced GPU and system memory usage across 6–8 GB GPUs and 16 GB PCs, and built-in console and PC graphics quality profiles.

> [!WARNING]
> **Reflex 2 Frame Warp is very experimental.** Leave this off unless testing; it can cause stutter, visual artifacts, or crashes, and changes frame-generation settings when enabled.

> [!WARNING]
> **DLSS 5 neural rendering is extremely experimental.** It is intended for testing only and can cause visual artifacts, stuttering, or crashes.

> [!TIP]
> **Graphics quality profile recommendation:** `ps5-pro.cmd` (balanced high-fidelity console profile) provides the best balance of visual fidelity and performance right now. `high-end-pc.cmd` pushes higher global illumination and streaming budgets that may exhibit artifacts on some setups.

> [!IMPORTANT]
> **Up-to-Date NVIDIA Drivers Required.** If you use an NVIDIA GPU, install a current driver before running this build. Outdated drivers can cause crashes, DLSS or Frame Generation errors, or visual artifacts.

## Getting started

1. Extract the release archive into a clean folder.
2. Run `launcher.cmd` to open the setup wizard and select your user-supplied Xbox Series (GDK) executable (or its folder), choose a graphics quality profile, and optionally import existing local saves.
3. After setup, launch via `launcher.cmd` or run one of the direct graphics quality profile shortcuts:
   - `ps5-pro.cmd` — balanced high-fidelity ray-tracing profile (12–16 GB+ GPUs)
   - `series-x.cmd` — Series X quality profile (12 GB+ GPUs)
   - `series-s.cmd` — Series S quality profile (8 GB GPUs)
   - `high-end-pc.cmd` — high-end PC graphics profile (16 GB+ GPUs)

A shortcut applies its graphics profile on the first launch, when you switch profiles, or when the profile file changes. Your saved resolution and borderless choices are preserved, and in-game `F10` menu changes carry over across repeat launches of the same profile.

The launcher automatically selects `bin\larp-znver5.exe` on AMD Zen 5 CPUs and `bin\larp.exe` on other supported x86-64-v3 CPUs. Set `LARP_CPU_VARIANT = x86-64-v3` or `LARP_CPU_VARIANT = znver5` in `env.ini` to override CPU variant selection manually.

## Graphics and frame generation

- **Reflex 2 Frame Warp** is off by default. On supported NVIDIA hardware, select **DLSS** as the frame generator, pick **3x** or **4x**, enable **Reflex 2 Frame Warp** on the NVIDIA tab, and restart (or set `frame_warp = on` in `options.ini`).
- **Skodar** stays on real frames whenever a valid camera is unavailable and resets its frame-generation history when the camera returns or rendering/output extents change. Setup checks for the Streamline libraries Skodar requires.
- The default frame cap is 60 FPS and the desired frame rate is 30 FPS (adjustable in `F10`). The `high-end-pc.cmd` profile uses Medium sun shadows, disables variable rate shading, and keeps `sync_interval = 2`.
- **Game > Effects** provides toggles for **Depth of field** and **Screen vignette** (both SDR and HDR).

## Launcher settings

- On an in-place upgrade, the launcher backs up existing configuration and preserves your title settings, `options.ini`, `env.ini` diagnostics variables, and HDR calibration. **Reset all** restores defaults after confirmation.
- Launching preserves explicit `default` values saved in your presets and fills in missing frame cap, desired frame rate, and upscaler mode entries.
- **Display > Output resolution from > This monitor** uses the active monitor's native pixels for the current session while keeping your saved `F10` resolution intact. Enable **Borderless fullscreen** on the Display tab to launch borderless.
- **Diagnostics > Driver & XMP/EXPO check** is enabled by default to flag outdated GPU drivers or memory running below rated speed. Set `system_checks = off` in `options.ini` to disable these checks.
- Windows display and system sleep are suppressed while a title is running and restored on exit.
- NVIDIA profile setup checks shader-heap configuration in both application and base profiles and writes selected driver options from the NVIDIA tab.
- This build stores compiled shaders in `cache-w5-experimental`, populated on first launch. `env.ini` overrides the runtime defaults documented in [BUILD.txt](BUILD.txt).

## Integrity and credits

This package includes source-compiled shader translation replacements and the 92-entry shader tuning table. File checksums are listed in [SHA256SUMS.txt](SHA256SUMS.txt).

This project builds on prior GPL-3.0-or-later Xbox Series compatibility-layer, shader-translator, and launcher open-source works and community contributors. See [THIRD-PARTY.md](THIRD-PARTY.md) and [THIRD-PARTY.txt](THIRD-PARTY.txt) for third-party SDK and open-source license notices. Engine and launcher source code is licensed under `GPL-3.0-or-later`; see [LICENSE](LICENSE).
