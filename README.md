<div align="center">

<h1>3DGS-BOST</h1>

**Background-oriented schlieren tomography with signed 3D Gaussians**

<a href="https://hyz617.github.io/3DGS-BOST/"><img src="https://img.shields.io/badge/Explore-3D_viewer-007968?style=flat-square" alt="Explore the 3D viewer"></a>
<img src="https://img.shields.io/badge/WebGL-2.0-253957?style=flat-square" alt="WebGL 2.0">
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-4169a1?style=flat-square" alt="MIT License"></a>

Yuanzhe He, Jingruo Chen, Ruilin Ye, Lianhao Feng, Yutao Zheng, Shijie Xu, Ning Liu, Weiwei Cai*, and Feihu Xu

Shanghai Jiao Tong University · University of Science and Technology of China

<sub>* Corresponding author · <a href="mailto:cweiwei@sjtu.edu.cn">cweiwei@sjtu.edu.cn</a></sub>

[Viewer](#interactive-3d-viewer) · [Showcase](#volumetric-showcase) · [Comparisons](#static-baseline-comparisons) · [Architecture](#architecture) · [Results](#key-benchmark-results) · [Release](#code--data-release) · [Contact](#contact)

</div>

## Release Notice

> **Release Notice:** Training source code, CUDA kernels, and full reproduction scripts will be released here upon paper acceptance. This showcase provides the paper overview, five interactive real-time 3D Gaussian reconstructions running directly in your browser, four rotating 3D volumetric previews, and static multi-method baseline comparisons.

![From multiple schlieren views to a reconstructed refractive-index field](assets/figures/fig0_graphical_abstract.png)

## Interactive 3D Viewer

**[Open the thermal plume in 3D ↗](https://hyz617.github.io/3DGS-BOST/?case=case2_plume)**

[Shear layer](https://hyz617.github.io/3DGS-BOST/?case=case1_shear) · [Thermal plume](https://hyz617.github.io/3DGS-BOST/?case=case2_plume) · [Fuel jet](https://hyz617.github.io/3DGS-BOST/?case=case3_jet) · [Spray flame](https://hyz617.github.io/3DGS-BOST/?case=case4_spray) · [Bunsen flame](https://hyz617.github.io/3DGS-BOST/?case=case7_bunsen)

Drag to orbit, Shift-drag to pan and scroll to zoom. On touchscreens, use one finger to orbit and two to pan or pinch. Switch to shaded ellipsoids to inspect each Gaussian’s orientation, or use the clipping planes to look inside the volume.

Each scene retains the 12,000 Gaussians with the highest product of absolute amplitude and geometric mean scale. A single spatial scale preserves physical proportions. The viewer colors individual amplitudes. The rotating volumes below sum the signed contributions before coloring the field.

To explore offline, serve the repository’s `docs/` directory on a local HTTP server and open it in a WebGL2 browser. All rendering code and scene assets are local.

## Volumetric Showcase

| [Thermal plume](https://hyz617.github.io/3DGS-BOST/?case=case2_plume) | [Fuel jet](https://hyz617.github.io/3DGS-BOST/?case=case3_jet) |
|:---:|:---:|
| ![Rotating turbulent plume](assets/demos/case2_thermal_plume_3d.gif) | ![Rotating cold fuel jet](assets/demos/case3_fuel_jet_3d.gif) |
| **[Spray flame](https://hyz617.github.io/3DGS-BOST/?case=case4_spray)** | **[Bunsen flame](https://hyz617.github.io/3DGS-BOST/?case=case7_bunsen)** |
| ![Rotating spray at 8 ms](assets/demos/case4_spray_flame_3d.gif) | ![Rotating laboratory flame](assets/demos/case7_bunsen_flame_3d.gif) |

Each loop rotates a single 3DGS-BOST reconstruction. Inferno shows the magnitude of the refractive-index perturbation in the thermal plume and premixed methane–air Bunsen flame, while blue and red indicate negative and positive refractive-index perturbations in the cold fuel jet and 6 MPa spray flame.

## Static Baseline Comparisons

[Shear-layer resolution](assets/figures/fig2_case1_mtf.png) · [Plume structure](assets/figures/fig3_case2_plume.png) · [Fuel injection](assets/figures/fig4_case3_jet.png) · [Spray sequence](assets/figures/fig5_case4_spray.png) · [Sparse views](assets/figures/fig6_case5_sparse_views.png)

![Laboratory flame reconstructions across methods](assets/figures/fig7_case7_real_flame.png)

![Measured and predicted flow for the laboratory flame](assets/figures/fig8_case7_real_flow.png)

The starred NeRIF images show a 1,300-step example. The nine-camera statistics use 1,800-step reconstructions.

## Architecture

Multi-view images measure how a refractive disturbance displaces the background. 3DGS-BOST represents the change in refractive index as a sum of signed, anisotropic Gaussians. Integrating their gradients along camera rays gives a closed-form prediction of the deflection in each view.

![Reconstruction pipeline and analytic projection of anisotropic Gaussians](assets/figures/fig1_architecture.png)

## Key Benchmark Results

The tables summarize the benchmark reconstructions reported in the manuscript across six synthetic benchmarks and a nine-camera premixed methane–air Bunsen flame experiment (all runtime and memory numbers measured on an NVIDIA L4 GPU).

| Synthetic benchmark | Relative $L_2$ of $\Delta\rho$ ↓ | Density SSIM ↑ | Held-out EPE (px) ↓ | L4 Time (s) ↓ | Peak VRAM (GiB) ↓ |
|:---|---:|---:|---:|---:|---:|
| Case 1 · Oblique shear layer ($160^3$) | **0.1103** | 0.9425 | 0.0170 | 64.9 | 1.15 |
| Case 2 · Turbulent thermal plume ($160^3$) | **0.0510** | 0.9394 | 0.0443 | 64.1 | 1.29 |
| Case 3 · Isothermal fuel jet ($64^3$) | **0.0924** | **0.9975** | **0.0036** | 52.6 | 1.67 |
| Case 4 · 6 MPa spray flame (8 ms / 5-frame mean) | **0.0810 / 0.0872** | **0.9976 / 0.9969** | **0.1109 / 0.1175** | 67.3 | 1.50 |

For the real premixed methane–air Bunsen flame, each of the nine cameras is withheld in turn for leave-one-camera-out optical-flow validation:

| Method (Laboratory flame, 9-camera leave-one-out) | Flow EPE (px) ↓ | Flow SSIM ↑ | Pearson $r$ ↑ | L4 Time (s) ↓ | Peak VRAM (GiB) ↓ |
|:---|---:|---:|---:|---:|---:|
| **3DGS-BOST** | 0.1381 | 0.7701 | 0.9680 | **75.5** | 1.16 |
| NeRIF | **0.1314** | **0.7728** | **0.9724** | 1629.0 | 9.20 |
| Tikhonov ($100^3$) | 0.3620 | 0.5042 | 0.8015 | 276.2 | 11.98 |
| SART ($100^3$) | 0.3320 | 0.5227 | 0.8269 | 219.7 | 12.46 |
| ART ($100^3$) | 0.3004 | 0.5359 | 0.8574 | 468.3 | **0.22** |
| Landweber ($100^3$) | 0.2972 | 0.5523 | 0.8641 | 1380.6 | 12.03 |

Under a sparser **5-training-view / 4-held-out-view** split of the same real flame on an NVIDIA L4, **3DGS-BOST** exhibits zero degradation (**0.1289 px** EPE, **0.7775** Flow SSIM — surpassing NeRIF's **0.7759** — in **80.4 s** and **1.14 GiB**), whereas NeRIF degrades to **0.1281 px** EPE and **0.7759** Flow SSIM in **1574.8 s** (**19.6×** slower) and **9.18 GiB** (**8.0×** higher VRAM).

## Code & Data Release

The [viewer](docs/index.html), [scene manifest](docs/data/manifest.json) and compact binary scenes are included under the [MIT License](LICENSE). Each 44-byte record holds eleven little-endian floats in this order — center coordinates, three principal standard deviations, a scalar-first unit quaternion and signed normalized amplitude. Multiply the amplitude by `amp_scale` to recover the coefficient. Multiply positions and scales by `unit_mm` and add the domain midpoint to positions only.

## Contact

**Weiwei Cai** · [cweiwei@sjtu.edu.cn](mailto:cweiwei@sjtu.edu.cn)
