# SplatVR demo

A ready-to-run demo of SplatVR: a stereo, foveated 3D Gaussian Splatting viewer written from scratch in CUDA.
This repository holds only the runnable demo (the viewer and one scene), not the source code.

## Download and run

1. Open **Releases** on the right side of this page and download `SplatVR_demo.zip` (about 250 MB).
2. Unzip the whole zip into a folder (right-click, Extract All). Do not run it from inside the zip.
3. Double-click `RUN_DEMO.bat`. It checks the graphics card, then opens the viewer full screen. Esc closes it.

If Windows shows "Windows protected your PC", click "More info", then "Run anyway".
Nothing is installed; to remove the demo, delete the folder.

## What the PC needs

- Windows 10 or 11, 64-bit.
- An NVIDIA graphics card: GTX 16 series, or RTX 20, 30, 40 or 50 series, with about 4 GB of graphics memory free.
  It does not run on Intel or AMD graphics.
- A recent NVIDIA driver.
- No webcam, Python, CUDA Toolkit or Visual Studio.

Built and tested on one laptop only (RTX 4070 Laptop GPU, Windows 11). The other card series are included
in the build but have not been tried.

## Keys

| Key | Action |
|---|---|
| left mouse drag | look around |
| W A S D, Q E | move, down / up |
| N | next viewpoint (press it if you get lost) |
| 1, 2, 3 | mono, side by side stereo, red-cyan stereo |
| F | foveation on / off: full detail only around the mouse pointer |
| Z | blue tint that shows the foveation zones |
| [ ] | size of the full-detail circle |
| T, R, J | stereo sort method, sort back end, fast path on / off |
| Tab, Esc | hide the text, quit |

The full list and a troubleshooting section are in `README_FIRST.txt` inside the zip.

## Credits and licence of the scene

The viewer is our own code. The bonsai scene is not ours: it is one of the official pre-trained models of
Kerbl, Kopanas, Leimkühler, Drettakis, "3D Gaussian Splatting for Real-Time Radiance Field Rendering",
SIGGRAPH 2023 (Inria GraphDeco), trained on the Mip-NeRF 360 dataset. It is for non-commercial research and
study use only. Please do not pass it on or publish it; the authors' page is
https://repo-sam.inria.fr/fungraph/3d-gaussian-splatting/

Libraries: CUDA / CUB (NVIDIA), GLFW (zlib licence).
