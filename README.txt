larp-more-better
================

A general-purpose Windows x64 compatibility and translation runtime for
Xbox Series (GDK) executables.

This build targets Windows x64 users with ray-tracing stability improvements
on AMD and NVIDIA GPUs, reduced GPU and system memory usage across 6-8 GB
GPUs and 16 GB PCs, and built-in console and PC graphics quality profiles.

Reflex 2 Frame Warp is very experimental. Leave this setting off unless
testing; it can cause stutters, visual artifacts, or crashes, and changes
frame-generation settings when enabled.

No game or proprietary title files are included. Supply your own Xbox Series
(GDK) executable. NVIDIA users must install an up-to-date driver before
running this build.

Getting started
---------------
Extract the zip into a clean folder, open launcher.cmd, and complete setup.
The launcher asks for your user-supplied Xbox Series (GDK) executable (or
its folder), lets you choose a graphics quality profile, and optionally
imports existing local saves. After setup you can launch via launcher.cmd
or use one of the direct graphics quality profile shortcuts:
  ps5-pro.cmd      balanced high-fidelity console profile (12-16 GB+ GPUs)
  series-x.cmd     Series X quality profile (12 GB+ GPUs)
  series-s.cmd     Series S quality profile (8 GB GPUs)
  high-end-pc.cmd  high-end PC graphics profile (16 GB+ GPUs)

The shortcuts apply a profile on first launch, when you choose a different
profile, or when its file changes. They keep your saved resolution and
borderless choices. Repeat launches of the same profile keep F10 edits.

The launcher picks bin\larp-znver5.exe on AMD Zen 5 and bin\larp.exe on
other supported x86-64-v3 CPUs. You can set LARP_CPU_VARIANT in env.ini.

Graphics and frame generation
-----------------------------
Reflex 2 Frame Warp defaults to off. On supported hardware, select DLSS
frame generation, choose 3x or 4x, enable Reflex 2 Frame Warp on the
NVIDIA tab and restart. The equivalent option is frame_warp = on.

Skodar skips frame generation when no valid camera is available and resets
its history when the camera returns or either rendering extent changes.
Setup checks for the Streamline files Skodar needs.

The default frame cap is 60 FPS and the desired frame rate is 30 FPS.
The high-end-pc.cmd profile uses Medium sun shadows, disables variable rate
shading, and keeps sync_interval = 2.

Launcher settings
-----------------
Upgrades back up your settings and keep your F10 options, Diagnostics
variables, and HDR calibration. Use Reset all to restore defaults.
This monitor changes resolution for the current session. Use Borderless
fullscreen to launch borderless.

Game > Effects includes Depth of field and Screen vignette switches.
The vignette switch works in SDR and HDR. Diagnostics includes a
Driver & XMP/EXPO check. Windows keeps the display and system awake while
a title runs.

The first launch populates cache-w5-experimental with shaders. See
BUILD.txt for build details and SHA256SUMS.txt for file checksums.

Source and licenses
-------------------
https://github.com/larp-more-better/larp-more-better/releases/download/v0.5.1/larp-more-better-v0.5.1-source-09feacd.zip
See THIRD-PARTY.txt and THIRD-PARTY.md for upstream and runtime license notices.
