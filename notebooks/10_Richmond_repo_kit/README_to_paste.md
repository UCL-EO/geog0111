<!-- Replace YOUR-USERNAME in the Open in Colab link with your GitHub username. -->
# Did the 2022 drought brown Richmond Park?

Summer greenness (Sentinel-2 NDVI) in Richmond Park, London, in July–August 2021 and in the 2022 drought, for grassland and for tree cover, with the Heathrow rainfall record as context.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR-USERNAME/richmond-park-drought/blob/main/richmond_park_drought.ipynb)

![NDVI of the July–August composites of 2021 and 2022, and the change between them](outputs/fig3_ndvi_maps.png)

## Result

- Grassland NDVI fell from 0.80 in 2021 to 0.54 in 2022, and about two-thirds of the grassland (283 of 416 ha) lost more than 0.2.
- Tree cover changed much less: from 0.86 to 0.78, with 8 % losing more than 0.2.
- Two summers give a difference between two years, not a trend. The limitations are in section 3 of the notebook.

## How to run it

1. Click **Open in Colab** above.
2. In the settings cell, set `EE_PROJECT` to your Google Earth Engine project ID.
3. Choose **Runtime → Run all**. It takes a few minutes, and the last cell downloads `outputs/` as a zip file.

## What is here

| File | What it is |
|---|---|
| `richmond_park_drought.ipynb` | The whole analysis: data, checks, processing, figures and interpretation |
| `outputs/fig1_heathrow_summer_rainfall.png` | June–August rainfall at Heathrow |
| `outputs/fig2_clear_images_per_summer.png` | How much of the park is clear in each Sentinel-2 image |
| `outputs/fig3_ndvi_maps.png` | NDVI in 2021 and 2022, and the change |
| `outputs/fig4_ndvi_by_land_cover.png` | Mean NDVI and browned share, by land cover |
| `outputs/ndvi_by_land_cover.csv` | The numbers behind Figure 4 |
| `outputs/heathrow_summer_rainfall.csv` | June–August rainfall for every year |
| `outputs/richmond_park_dNDVI_2022_minus_2021.tif` | NDVI change map: GeoTIFF, British National Grid, 10 m |

No raw data are stored here: the notebook downloads them each time it runs.

## Data and credits

- **Sentinel-2** surface reflectance (`COPERNICUS/S2_SR_HARMONIZED`): contains modified Copernicus Sentinel data (2021–2022).
- **Cloud Score+** (`GOOGLE/CLOUD_SCORE_PLUS/V1/S2_HARMONIZED`), CC BY 4.0: Pasquarella et al. (2023).
- **ESA WorldCover 10 m 2021 v200**, CC BY 4.0: © ESA WorldCover project / Contains modified Copernicus Sentinel data (2021) processed by ESA WorldCover consortium.
- **Park boundary**: UNEP-WCMC and IUCN (2026) Protected Planet: The World Database on Protected Areas (WDPA), release current in Google Earth Engine in December 2026, [www.protectedplanet.net](https://www.protectedplanet.net). Used under the Protected Planet terms: the boundary is fetched when the notebook runs and is not stored here.
- **Heathrow station record**: Met Office historic station data, Open Government Licence.
- Processed with **Google Earth Engine** (Gorelick et al., 2017).

Full references are at the end of the notebook.

## About

A worked example for GEOG0111 Scientific Computing, UCL Department of Geography, 2026–27, by Martin Mokroš. The code is under the MIT licence (see `LICENSE`).
