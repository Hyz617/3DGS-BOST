<div align="center">

<h1>3DGS-BOST</h1>

**Background-oriented schlieren tomography with signed 3D Gaussians**

<a href="https://hyz617.github.io/3DGS-BOST/"><img src="https://img.shields.io/badge/Explore-3D_viewer-007968?style=flat-square" alt="Explore the 3D viewer"></a>
<img src="https://img.shields.io/badge/WebGL-2.0-253957?style=flat-square" alt="WebGL 2.0">
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-4169a1?style=flat-square" alt="MIT License"></a>

Yuanzhe He, Jingruo Chen, Ruilin Ye, Lianhao Feng, Yutao Zheng, Shijie Xu, Ning Liu, Weiwei Cai*, and Feihu Xu

Shanghai Jiao Tong University · University of Science and Technology of China

<sub>* Corresponding author · <a href="mailto:cweiwei@sjtu.edu.cn">cweiwei@sjtu.edu.cn</a></sub>

[Viewer](#interactive-3d-viewer) · [Showcase](#volumetric-showcase) · [Comparisons](#static-baseline-comparisons) · [Architecture](#architecture) · [Release](#code--data-release) · [Contact](#contact)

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

## Code & Data Release

The [viewer](docs/index.html), [scene manifest](docs/data/manifest.json) and compact binary scenes are included under the [MIT License](LICENSE). Each 44-byte record holds eleven little-endian floats in this order — center coordinates, three principal standard deviations, a scalar-first unit quaternion and signed normalized amplitude. Multiply the amplitude by `amp_scale` to recover the coefficient. Multiply positions and scales by `unit_mm` and add the domain midpoint to positions only.

## Contact

**Weiwei Cai** · [cweiwei@sjtu.edu.cn](mailto:cweiwei@sjtu.edu.cn)
