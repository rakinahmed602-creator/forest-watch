# 🌳 Forest Watch: AI deforestation monitoring for Borneo

**Forest Watch finds forest that was cleared between 2019 and 2024 in free Sentinel-2 satellite images, then estimates how much CO₂ was released.** It runs as a live website: draw a box anywhere in the tropics, and a deep-learning model analyses that area in about a minute.

### 👉 [Try the live map](https://rakinahmed602-creator.github.io/forest-watch/) · [Training notebook](forest_watch_training.ipynb) · [Server code (FastAPI + Docker)](https://github.com/rakinahmed602-creator/forest-watch-api)

| Sentinel-2, 2019 | Sentinel-2, 2024 |
|---|---|
| ![Tatau, Sarawak in 2019](sarawak_2019.png) | ![Tatau, Sarawak in 2024](sarawak_2024.png) |

*Tatau, Sarawak (Malaysia), 8 × 8 km. Forest on the right of the 2019 image has become oil-palm blocks and bare ground by 2024. The model marks these areas in red on the map.*

---

## What it does

- **Example areas (instant):** two study areas, in Sarawak (Malaysia) and West Kalimantan (Indonesia), with a 2019 → 2024 image slider and red outlines of cleared areas. Click an area to see its hectares and CO₂.
- **Analyse your own area (live AI):** draw a box up to 5 × 5 km. The server downloads Sentinel-2 images for both years from Google Earth Engine, runs the model, and returns:
  - cleared areas as map shapes, with hectares and CO₂ for each
  - the total CO₂, with a low–high range
  - how well the result agrees with the [Hansen Global Forest Change](https://glad.earthengine.app/view/global-forest-change) map for that box
  - the share of the box hidden by cloud gaps
- **Download** any result as GeoJSON, to open in QGIS or other GIS tools.

## Results

The model was trained on the west half of the Sarawak area. It was tested on the east half (held out) and on Kalimantan, a different region it **never saw during training**.

| Test area | IoU | Precision | Recall |
|---|---|---|---|
| Sarawak, east half (held out) | 0.416 | 0.451 | 0.841 |
| West Kalimantan (never seen) | **0.476** | 0.661 | 0.631 |

*Final model: an ensemble that averages 3 U-Nets trained with different random seeds. IoU, precision and recall are measured against Hansen forest-loss pixels for 2020–2024.*

**CO₂ in the example areas**

| Area | Cleared | Forest biomass (NASA GEDI) | CO₂ released (estimate) |
|---|---|---|---|
| Tatau, Sarawak | 2,294 ha | 164 t/ha | ~649,400 t (range 422k–803k) |
| Ketapang, W. Kalimantan | 1,034 ha | 252 t/ha | ~448,700 t (range 331k–561k) |

**Live test:** a 3.0 × 3.2 km box drawn in Sarawak gave 716 ha cleared and ~186,900 t CO₂ in 49 seconds, with recall 0.93 against the Hansen map.

## How it works

```
Sentinel-2 2019 ─┐
                 ├─► 15-channel input ─► 3 U-Nets (averaged) ─► cleared-forest mask ─► shapes + hectares
Sentinel-2 2024 ─┘                                                         │
                                                  NASA GEDI biomass ──────┴─► CO₂ estimate
```

1. **Images:** yearly median composites of Sentinel-2 (bands B2, B3, B4, B8, 10 m), with clouds and shadows removed using the scene-classification layer.
2. **Input:** 15 channels per pixel: the 2019 bands, the 2024 bands, their difference, and NDVI (a vegetation index) for 2019, 2024 and the change.
3. **Labels:** Hansen forest loss for 2020–2024. Plantation areas where the labels are very fragmented (noisy) were removed from training.
4. **Model:** U-Net in PyTorch, trained with BCE + Dice loss. Three copies trained with different seeds are averaged, which makes results steadier.
5. **CO₂:** cleared hectares × forest biomass × 0.47 (carbon fraction) × 44/12 (carbon → CO₂). Biomass comes from NASA GEDI L4B, using nearby intact forest.

All of these steps, plus the evaluation and the radar experiment, are in the [training notebook](forest_watch_training.ipynb) (Google Colab, PyTorch, Earth Engine).

## Experiment: does radar help?

Sentinel-1 radar sees through clouds, so I tested adding it to the optical images. Each model was trained 3 times (mean ± std of IoU):

| Model | Sarawak (held out) | Kalimantan (never seen) |
|---|---|---|
| Optical only | 0.403 ± 0.015 | **0.470 ± 0.012** |
| Optical + radar | 0.416 ± 0.009 | 0.419 ± 0.075 |

Radar helped slightly on the training region, but it made results **worse and much less stable on the new region**. The likely cause is domain shift: radar is sensitive to terrain and moisture, which differ between the two areas. The final model therefore uses optical images only.

## Live system

| Part | Technology |
|---|---|
| Website | Leaflet.js on GitHub Pages ([index.html](index.html)) |
| API | FastAPI in Docker on Render (free plan, Singapore) |
| Data | Google Earth Engine, accessed through a service account |
| Model | PyTorch on CPU, run in 256 px tiles to fit in 512 MB of memory |

The API repo is [forest-watch-api](https://github.com/rakinahmed602-creator/forest-watch-api). To protect the free server, it allows one analysis at a time and 20 requests per hour per visitor. The free server sleeps after 15 minutes without use, so the first request can take about a minute while it wakes up. The website shows a status light while this happens.

## Limits (read before using the numbers)

- **Labels are not perfect.** Hansen data is used as the reference, but it has its own errors, so the scores above are approximate.
- **Plantations look like deforestation.** Replanting oil palm or clearing a timber plantation is detected as "cleared", even though it is not natural forest loss.
- **CO₂ is a rough, lower estimate.** It counts above-ground trees only, not roots, soil or peat, and it assumes the cleared land held forest like its intact neighbours.
- **Fixed years.** Only 2019 → 2024 is compared, the same years the model was trained on.
- **Tropics.** The model was trained in Borneo, and GEDI biomass only exists between 51.6° N and 51.6° S.

## Data sources

- [Sentinel-2 surface reflectance](https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S2_SR_HARMONIZED) (Copernicus / ESA)
- [Sentinel-1 radar](https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S1_GRD) (Copernicus / ESA), used in the radar experiment
- [Hansen Global Forest Change](https://developers.google.com/earth-engine/datasets/catalog/UMD_hansen_global_forest_change_2024_v1_12) (University of Maryland)
- [NASA GEDI L4B above-ground biomass](https://developers.google.com/earth-engine/datasets/catalog/LARSE_GEDI_GEDI04_B_002)
- Basemap imagery: Esri World Imagery and OpenStreetMap

Earth Engine is used for non-commercial, academic purposes.

## Author

**Rakin Ahmed** · Final-year BSc Computer Science (AI), Taylor's University, Malaysia

[LinkedIn](https://www.linkedin.com/in/arsalan-rakin-ahmed/) · [GitHub](https://github.com/rakinahmed602-creator) · rakinahmed602@gmail.com
