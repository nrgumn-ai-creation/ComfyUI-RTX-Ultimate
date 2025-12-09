# ComfyUI RTX Ultimate v2.2

One-click Windows installer for ComfyUI with an optimized RTX stack:

- PyTorch 2.8.0 + CUDA 12.9
- Triton 3.5.1 (Windows)
- SageAttention 2.2.0
- Optimized launchers (SageAttention + TorchCompile + LOW_VRAM)

This repository contains the scripts and documentation used to build the public installer available on my website.

Goal: make it easy for Windows + RTX users to get a reproducible, high-performance ComfyUI setup without fighting with wheels, Triton builds or SageAttention imports.

---

## Features

- Fresh ComfyUI installation on Windows 10/11
- Installs a pinned stack: PyTorch 2.8.0 + CUDA 12.9 + Triton 3.5.1
- Installs SageAttention 2.2.0 (FP8 attention kernels)
- Provides optimized launch scripts:
  - launch_ultimate.bat  → SageAttention + TorchCompile + --lowvram
  - launch_safe.bat      → safe fallback (no SageAttention / no TorchCompile)
- Includes full benchmark logs and documentation

---

## What gets installed

The installer sets up:

- ComfyUI (fresh clone / install)
- Python environment suitable for PyTorch 2.8.0 + CUDA 12.9
- PyTorch 2.8.0 (CUDA 12.x wheels)
- Triton 3.5.1 (Windows build compatible with this stack)
- SageAttention 2.2.0
- Launch scripts configured for:
  - --lowvram
  - attention_mode="sageattn"
  - TorchCompile enabled at workflow level (where relevant)

Everything is pinned so that the setup is reproducible.

---

## System requirements

- Windows 10 / 11 (64-bit)
- NVIDIA RTX 3000 / 4000 / 5000 series
- Recommended VRAM:
  - 12 GB+ for video workflows (InfiniteTalk, AnimateDiff, WAN, etc.)
  - 8 GB is fine for image-only workflows
- ~10 GB free disk space
- Git for Windows
- Internet connection for the first install

---

## Quick start (with the packaged installer)

This section describes how to use the packaged ZIP (not included directly here).  
The same structure can be reproduced using the scripts in this repo.

1. Download and extract ComfyUI_RTX_Ultimate_v2.2.zip
2. Open the ONE_CLICK_INSTALLER/ folder
3. Run:

   install_comfyui_ultimate_v2.2.bat

4. Once the installation is complete, start ComfyUI with:

   launch_ultimate.bat

This will launch ComfyUI with SageAttention + TorchCompile + --lowvram enabled.

A fallback launcher launch_safe.bat is also provided for troubleshooting (no SageAttention / no TorchCompile).

---

## Benchmark summary (RTX 5080 16 GB)

Benchmark workflow:

- InfiniteTalk audio-driven video
- 452 frames, 832×464
- 7 overlapping windows, 6 steps
- WAN 14B GGUF model
- Windows 11, RTX 5080 16 GB

Baseline (PyTorch only, LOW_VRAM):

- Command: python main.py --lowvram
- Total time: 23m28s
- Peak VRAM: ~13.8 GB

Optimized (SageAttention + TorchCompile + LOW_VRAM):

- Command: python main.py --lowvram --use-sage-attention
- Workflow: attention_mode="sageattn", TorchCompile enabled
- Total time: 10m12s
- Same ~13.8 GB peak VRAM

Result:

- About 2.3× faster
- About 56.6% time reduction on a real long-form video workflow

---

## Repository structure

Typical structure of the packaged installer:

ComfyUI_RTX_Ultimate_v2.2/
├─ README.md
├─ START_HERE.md
└─ ONE_CLICK_INSTALLER/
   ├─ install_comfyui_ultimate_v2.2.bat
   ├─ scripts/
   │  ├─ launch_ultimate.bat
   │  └─ launch_safe.bat
   ├─ guides/
   │  ├─ QUICKSTART.md
   │  ├─ BENCHMARK_RESULTS.md
   │  ├─ PACKAGE_STRUCTURE.md
   │  └─ TROUBLESHOOTING.md
   └─ benchmark/
      └─ BENCHMARK_RESULTS_FULL.md

This GitHub repository mirrors the logic and scripts used to generate that package.

---

## Documentation & downloads

Full documentation and public download of the ZIP package are available here:

https://www.nrgumnaicreation.com/comfyui-rtx-optimization-guide.html

---

## License

This repository is offered under the MIT License.

You are free to use, modify and redistribute the scripts.  
Attribution is appreciated but not required.  
Created by NRGUMN AI CREATION for the ComfyUI community.
