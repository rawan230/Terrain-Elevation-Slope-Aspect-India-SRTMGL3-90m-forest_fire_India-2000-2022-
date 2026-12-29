# 🏔️ Step 5a — Terrain: Elevation, Slope, Aspect

Part of the pipeline for **forest fire susceptibility mapping of India (2000–2022)**. This step supplies three of the
15 predictor variables of Biswas et al. (2025): elevation, slope and aspect.

**Notebook:** [`Step5a_Terrain_Elevation_Slope_Aspect.ipynb`](Step5a_Terrain_Elevation_Slope_Aspect.ipynb)
**Kernel:** `firerisk-anaconda3` (Python 3.12.7) **Feeds:** Step 6 (integrated table) and the CDR-PINO input stack.

## Why these variables
**Slope** accelerates upslope fire spread by preheating fuel (Rothermel 1972). **Aspect** controls solar exposure:
south- and west-facing slopes in the northern hemisphere receive more insolation, run drier and carry more flammable
fuel. **Elevation** is a proxy for the temperature and vegetation-zone gradients that shape fuel type and moisture.
In the reference study slope is the second-largest model contribution (16.7 %).

## Method (and why)
| Choice | Reason |
|---|---|
| SRTMGL3 90 m DEM (Farr et al. 2007), mosaicked from four OpenTopography latitude bands (6.5–14.25, 14.25–22.0, 22.0–29.75, 29.75–37.5 °N) | a single full-India request exceeds the 90 m product's area cap |
| Horn (1981) 3 × 3 weighted finite difference, GPU-vectorised, at native 90 m **before** resampling | slope/aspect from a downsampled DEM would smooth away the terrain detail that makes them predictive |
| Latitude-corrected pixel spacing (longitude spacing shrinks by 20.2 % from south to north) | a flat degree-to-km conversion would bias every gradient |
| Aspect encoded as sin and cos (a categorical 8-class version is also exported) | degrees have a 0/360° discontinuity |
| `nodata = 0` (ocean and voids) resolved with a 15 km coastal-proximity buffer | separates genuine low coastal land from void artefacts |
| Area-averaging from 90 m to the 1/120° grid | preserves cell means |

A Zevenbergen–Thorne slope correlates with Horn slope at r = 0.9998 (ΔAUC 0.0000); slope computed from a 0.25° DEM is
about 20× smaller, so the DEM scale is stated whenever slope is compared with another study.

## Results (India mask of 4,160,768 cells)
| Variable | Resolution | Min | Max | Mean | P95 |
|---|---|---:|---:|---:|---:|
| Elevation (m) | native ~1 km | −46.9 | 8,068.9 | 736.5 | 4,400.7 |
| Elevation (m) | 0.25° comparison | −0.2 | 6,163.2 | 771.2 | — |
| Slope (°) | native ~1 km | 0.00 | 69.63 | 5.72 | 28.65 |
| Slope (°) | 0.25° comparison | 0.00 | 38.36 | 5.95 | — |
| Aspect | native ~1 km | — | — | 161.1° (circular mean) | — |

The −46.9 m minimum is located at the Neyveli open-cast lignite mines and is most likely real terrain (the 5th
percentile is already +25.9 m).

**Fire coincidence** (all 541,545 Step 1 fire points):
- **Slope:** fire points sit at 12.35° against 5.72° nationally (+116 %). Slopes of 15–20° are 4.8× over-represented
  among fires; flat terrain (0–5°) is under-represented (0.33×).
- **Elevation:** non-monotonic. Forest bands of 500–2000 m are 2.0–5.2× over-represented; low agricultural land
  (< 200 m, 0.40×) and high alpine terrain (> 3000 m, 0.03×) are under-represented. Fire-point mean 637.1 m against
  736.5 m nationally.
- **Aspect:** flat terrain is almost absent from fire points (0.06×); the circular mean aspect of fire points is 249°
  (west-southwest) against 161° nationally, and W/SW/NW are the most enriched sloped classes (2.11×, 1.77×, 1.83×).

## Outputs
```
Terrain_Outputs/
├── India_SRTMGL3_DEM_mosaic.tif                              (not tracked, ~1.3 GB)
├── T1_Elevation_native_1km.tif / _comparison_025deg.tif      (not tracked)
├── T2_Slope_native_1km.tif / _comparison_025deg.tif          (not tracked)
├── T3_Aspect_native_1km.tif / _comparison_025deg.tif         (not tracked)
├── T3b_Aspect_8class_native_1km.tif / _comparison_025deg.tif (not tracked)
├── Terrain_summary_statistics.csv, Terrain_aspect_summary.csv, Terrain_Fire_Coincidence.csv
└── Terrain_Spatial_Maps.png, Terrain_Fire_Coincidence.png
```
`verification/` holds an independent recalculation of these statistics from the raw data. The DEM mosaic is excluded
from git; regenerate it with OpenTopography's `globaldem` API using the latitude-banded requests in the notebook.

## How to run
```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.kernel_name=firerisk-anaconda3 --ExecutePreprocessor.timeout=3600 "Step5a_Terrain_Elevation_Slope_Aspect.ipynb"
```
Needs the DEM mosaic plus Step 1's fire-point file and Step 2's NDVI grid reference. Never run it while another
GPU-heavy kernel is active.

## References
- Biswas, U., Mahato, S., & Joshi, P. K. (2025). *Environmental Science and Pollution Research*, 32(8), 4856–4878.
  DOI: 10.1007/s11356-025-35982-8.
- Horn, B. K. P. (1981). Hill shading and the reflectance map. *Proc. IEEE*, 69(1), 14–47.
- Farr, T. G. et al. (2007). The Shuttle Radar Topography Mission. *Rev. Geophys.*, 45, RG2004.
- Rothermel, R. C. (1972). *A mathematical model for predicting fire spread in wildland fuels.* USDA Forest Service
  Research Paper INT-115.

## License
No license has been chosen yet for this repository's code.
