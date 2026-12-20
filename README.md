# Project Portfolio

This portfolio brings together figures and project summaries from two ocean-science projects. Each figure is stored in this repository; the original project repositories and full READMEs are linked below.

## Bush Hill Seeps ADCP: Robust Statistics

**Source:** [Oceanography_Seeps_2024](https://github.com/JamesSolow/Oceanography_Seeps_2024) · [Full README](https://github.com/JamesSolow/Oceanography_Seeps_2024/blob/main/README.md)

This project analyzes acoustic Doppler current profiler (ADCP) data from methane seeps at Bush Hill in the Gulf of Mexico. It combines Huber iteratively reweighted least squares, Hampel filtering, generalized Gaussian fits, and Gaussian mixture models to separate bubble contamination from oceanographic flow.

### Robust fitting and bubble separation

![Huber fit showing raw beam velocities, trust-region outliers, and per-beam probability-density fits](assets/oceanography-seeps-2024/HuberFit.png)

![Gaussian mixture model example showing raw beams, bubble-assigned pings, and probability-density fits](assets/oceanography-seeps-2024/GMM_Fit.jpg)

### Velocity results

The horizontal-velocity comparisons show small differences between raw and cleaned records. For vertical velocity, the mixture model removes false upward motion associated with rising bubbles.

| Eastward velocity (U) | Northward velocity (V) |
|---|---|
| ![U in earth coordinates: GMM-cleaned and raw velocity comparison](assets/oceanography-seeps-2024/U_GMM_raw_Compare.png) | ![V in earth coordinates: GMM-cleaned and raw velocity comparison](assets/oceanography-seeps-2024/V_GMM_raw_Compare.png) |

| Vertical velocity, beams 1–4 (W14) | Vertical velocity, beam 5 (W5) |
|---|---|
| ![W14 in earth coordinates: GMM-cleaned and raw velocity comparison](assets/oceanography-seeps-2024/W14_GMM_raw_compare.png) | ![W5 in earth coordinates: GMM-cleaned and raw velocity comparison](assets/oceanography-seeps-2024/W5_GMM_raw_compare.png) |

![Eight-point signed shear: raw versus 36-hour low-pass shear](assets/oceanography-seeps-2024/Signed_Shear_Raw_vs_SLP.png)

![U 36-hour low-pass velocity over the water column, with near-bed detail](assets/oceanography-seeps-2024/U_GMM_LP36.png)

![V 36-hour low-pass velocity over the water column, with near-bed detail](assets/oceanography-seeps-2024/V_GMM_LP36.png)

### Bathymetric influence

![Effect of local bathymetry on vertical velocity](assets/oceanography-seeps-2024/BathymetryW.png)

![Bathymetric strike and shear-reversal diagnostics](assets/oceanography-seeps-2024/BathymetryStrikeShearReversal.png)

### Directional drag

![Near-bed drag coefficient by flow direction, with first-harmonic fit, 95% bootstrap band, and 12-sector estimates](assets/oceanography-seeps-2024/Directional_Drag_Law.png)

## Duplin River Delft3D FM Model

**Source:** [Deltf3d](https://github.com/JamesSolow/Deltf3d) · [Full README](https://github.com/JamesSolow/Deltf3d/blob/main/README.md)

This project models the Duplin River estuary on Sapelo Island, Georgia, using Delft3D Flexible Mesh. It examines residual circulation, estuarine exchange flow, salt flux, stratification, and model skill against observations. The unstructured domain contains about 186,000 cells; the model compares standard CUDEM bathymetry with a higher-resolution version corrected using in-situ depths.

### Eulerian residual velocity by transect

February 2017 residual-velocity fields from the ten-layer model, shown for four transects along the estuary.

| Transect 1 | Transect 2 |
|---|---|
| ![February 2017 Eulerian residual velocity at transect 1](assets/delft3d/Transect_1_eulerian_201702.png) | ![February 2017 Eulerian residual velocity at transect 2](assets/delft3d/Transect_2_eulerian_201702.png) |

| Transect 3 | Transect 4 |
|---|---|
| ![February 2017 Eulerian residual velocity at transect 3](assets/delft3d/Transect_3_eulerian_201702.png) | ![February 2017 Eulerian residual velocity at transect 4](assets/delft3d/Transect_4_eulerian_201702.png) |

### Salt-flux components

Lerczak flux-component time series for February 2017–February 2018, decomposed into river, exchange-flow, and tidal contributions.

| Transect 1 | Transect 2 |
|---|---|
| ![Salt-flux component time series at transect 1](assets/delft3d/Transect_1_flux_components.png) | ![Salt-flux component time series at transect 2](assets/delft3d/Transect_2_flux_components.png) |

| Transect 3 | Transect 4 |
|---|---|
| ![Salt-flux component time series at transect 3](assets/delft3d/Transect_3_flux_components.png) | ![Salt-flux component time series at transect 4](assets/delft3d/Transect_4_flux_components.png) |

### Model verification

| Water level at GCE10, 2017 | Salinity skill at GCE6 and GCE10, 2017 |
|---|---|
| ![Observed and modeled water levels at GCE10, including Willmott skill](assets/delft3d/gce10_water_level_2017.png) | ![Observed and modeled salinity and skill at GCE6 and GCE10](assets/delft3d/salinity_skill_gce6_gce10_2017.png) |

![Observed and modeled 2017 salinity at GCE3, GCE10, and GCE6](assets/delft3d/Salinity_AT_GCE.png)
