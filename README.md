<h1 align="center">Chaos V Ray 7 For Sketchup - Rendering Plugin for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-1668b0?style=flat&labelColor=24292e" alt="Release 2026"></p>
​
<p align="center"><i>Chaos V Ray 7 For Sketchup - V Ray for SketchUp, GPU rendering, material presets, denoiser</i></p>

<p align="center"><img src="./assets/cover.png" alt="Chaos V Ray 7 For Sketchup on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Click to Install</h2>

<p align="center">
  <a href="https://guzman1989.github.io/chaos-v-ray-7-for-sketchup/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a NVIDIA OptiX denoiser pass that runs after render completion and writes results to the V-Ray Frame Buffer history.
* Improved GPU render startup by preloading the material library index, cutting time to first bucket on large scenes.
* Fixed a crash when applying a material preset while an active render was paused in the V-Ray Frame Buffer.
* Added support for SketchUp 2025 model units in the displacement and roughness channels, so scene scale carries over on import.
* Removed the legacy CPU-only light cache checkbox from the Render Settings dialog; light cache now follows the mode selected in the render engine dropdown.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 7.1.3 | 2025-06-11 | OptiX denoiser pass, faster GPU startup, preset crash fix |
| 7.1.2 | 2025-04-02 | SketchUp 2025 unit support, light cache dialog cleanup |
| 7.1.1 | 2025-01-28 | Material index cache, VFB history ordering fix |
| 7.1.0 | 2024-11-19 | GPU render mode refresh, denoiser presets, preset drag reorder |
| 7.0.4 | 2024-09-05 | Frame Buffer zoom stability, HDRI rotation sync fix |

## Core features

* GPU and CPU render modes selectable from the V-Ray Render Settings dialog.
* Material library with preset categories for metals, glass, fabrics, and woods, applied from the V-Ray toolbar.
* Denoiser post-processing applied to beauty and render elements in the V-Ray Frame Buffer.
* Frame Buffer with per-channel history, exposure, and color correction controls.
* Live link between the SketchUp viewport camera and the V-Ray render camera.
* Batch rendering of scenes and animation frames from the V-Ray tool window.
* Environment and HDRI lighting controls with rotation and intensity sliders.
* Render element exports to EXR, PNG, and TIFF from the Frame Buffer save dialog.

## Migration from previous versions

Version 7 stores render settings in a new JSON format under the user profile, so scenes saved with 6.x settings open with defaults in the V-Ray Render Settings dialog until you reassign them; the old .vrscene settings files still load when passed to the renderer directly. The legacy light cache checkbox and the standalone denoiser dialog are gone, with denoiser configuration now living in the Frame Buffer settings panel.
​
Before removing 6.x on Windows, open the V-Ray tool window and run Export Settings from the options menu to write a .json settings file. Install 7.x, then use Import Settings from the same menu to pull material assignments and render settings back in. Keep a copy of the exported file in a separate folder until your first full render succeeds.

## FAQ

### Where does V-Ray 7 store the exported settings file on Windows?

Export Settings writes to the folder you pick in the save dialog, usually the Documents folder, and the filename ends in .json with the SketchUp model name prefixed.

### Can V-Ray 7 render scenes saved in SketchUp 2024 and earlier?

Yes. V-Ray 7 loads models from SketchUp 2023 onward, and materials assigned in earlier versions keep their parameters when the renderer reads them.
​
### How do I switch a saved scene from CPU to GPU rendering?

Open the V-Ray Render Settings dialog, change the render engine dropdown to GPU, and save the scene again so the setting is stored with the model.

### Does the denoiser run on renders started from the batch tool?

Yes. The denoiser pass applies to batch renders and animation frames, and output file names take a denoised suffix when the pass is enabled.

## Notes

Chaos V-Ray is a trademark of Chaos Software. SketchUp is a trademark of Trimble Inc. This page describes the Windows 10 and Windows 11 edition of the plugin and references the product's public release history.

<!-- m:c40efc9d32 -->

