# dVHI Kak Commune: a 10 m, seasonally adaptive drought index

A Dynamic Vegetation Health Index (dVHI) for commune-scale drought monitoring in Kak commune, Basedth District, Kampong Speu Province, Cambodia (about 21.8 km²), using satellite data for 2021 to 2025 and a household survey of 123 rice-farming families.

**Interactive app:** https://gee-geotech.projects.earthengine.app/view/dvhikak

![dVHI Kak Commune app: overview and drought map](images/app_overview.webp)

## Why this index

Drought is the most damaging natural hazard for smallholder rice farming in Cambodia, but routine drought monitoring at commune scale is limited by coarse satellite indices (250 m to 4 km). The standard Vegetation Health Index (VHI; Kogan, 1995) also weights vegetation condition and temperature condition equally (α = 0.5), which may not reflect how drought shows up in a monsoon rice landscape.

This study builds a 10 m VHI whose weight is calibrated from local rainfall data, season by season, and checks the results against what farmers reported.

## Study area

![Study area: Southeast Asia, Cambodia and Kak commune](images/fig2_study_area.webp)

## Data and method

| Data | Resolution and period | Use |
| --- | --- | --- |
| Sentinel-2 SR (harmonised) | 10 m, 2021 to 2025 | Monthly NDVI for the Vegetation Condition Index (VCI) |
| Landsat 8/9 Level 2 | 30 m, 2021 to 2025 | Land surface temperature for the Temperature Condition Index (TCI) |
| MODIS MOD13Q1 | 250 m, 2000 to 2020 | 21-year NDVI percentile baseline (5th and 95th percentiles) |
| CHIRPS daily | about 5.5 km, 2000 to 2025 | 1-month standardised rainfall anomaly (SRA-1) |

The workflow has five phases:

1. **Data and preprocessing:** cloud masking, reflectance scaling, LST conversion and monthly composites clipped to the commune.
2. **Monthly indices:** VCI = (NDVI - NDVI_p5) / (NDVI_p95 - NDVI_p5) against the MODIS baseline; TCI = (LST_max - LST) / (LST_max - LST_min); SRA-1 as a z-score per calendar month against 2000 to 2020.
3. **Seasonal weight calibration:** Spearman rank correlation between monthly VCI or TCI and SRA-1 one month later, separately for the wet season (May to October) and the dry season (November to April). The weight α = |ρ_VCI| / (|ρ_VCI| + |ρ_TCI|) is used only when both correlations are significant (p < 0.05) and have the same sign. Otherwise the standard 0.5 is kept.
4. **dVHI and classification:** annual dVHI combines the wet and dry season values by their number of valid months, and is classified into five drought classes (Kogan, 1995).
5. **Household survey:** all 123 rice-farming households in Trapeang Teab (39) and Phchoek (84) villages, February to April 2026, asked about the 2024 and 2025 seasons (100% response).

All processing, including the statistics, runs in Google Earth Engine (JavaScript). Outputs are 10 m GeoTIFFs in EPSG:32648.

![Figure 1: dVHI methodology framework](images/fig1_framework.webp)

## Calibration and validation

| Result | Value |
| --- | --- |
| Wet-season weight α_wet | 0.580 (ρ_VCI = 0.696, p = 0.001; ρ_TCI = 0.505, p = 0.027) |
| Dry-season weight α_dry | 0.5 (calibration not significant, standard value kept) |
| Bootstrap 95% CI for α_wet (1000 resamples) | 0.43 to 0.80 (interquartile range 0.535 to 0.628) |
| Leave-one-year-out cross-validation | MAE 0.004 dVHI units; α_wet 0.497 to 0.633 across folds |
| Sensitivity of r(VHI, SRA-1) to α from 0.2 to 0.8 | varies by only 0.016 (0.322 to 0.337) |

![Figure 4: lag analysis and seasonal alpha calibration](images/fig4_alpha_calibration.webp)

## Annual results

| Year | Rain (mm) | SRA (z) | dVHI | Standard VHI | Drought class |
| --- | --- | --- | --- | --- | --- |
| 2021 | 1,604 | +0.61 | 0.239 | 0.261 | Moderate |
| 2022 | 1,605 | +0.61 | 0.327 | 0.379 | Mild |
| 2023 | 1,341 | -0.79 | 0.301 | 0.341 | Mild (driest year) |
| 2024 | 1,484 | -0.03 | 0.294 | 0.282 | Moderate |
| 2025 | 1,805 | +1.67 | 0.425 | 0.422 | No drought |

The lowest dVHI in 2021 came despite above-average annual rainfall: vegetation stayed very low from May to July, during a mid-season rainfall gap, and recovered only from August. The second-lowest value, in 2024, followed the driest year (2023).

![Figure 6: annual dVHI and rainfall anomaly](images/fig6_annual_dvhi.webp)

## Spatial results

Share of the commune in each drought class (2021 to 2025 mean, 10 m pixels):

| Product | No drought | Mild | Moderate | Severe |
| --- | --- | --- | --- | --- |
| Standard VHI (α = 0.5) | 10.3% | 49.5% | 40.2% | 0.0% |
| dVHI (calibrated α) | 10.1% | 43.4% | 41.3% | 5.3% |

The calibrated weight mainly sharpens the dry end of the distribution: it identifies 5.3% of the commune as severe drought, where the standard VHI finds none.

![Figure 8: spatial dVHI products](images/fig8_spatial_dvhi.webp)

Panels (c) and (d) show an exploratory pixel-by-pixel weight. Each pixel is estimated from about 19 observations, so these panels are illustrative and are not used for the reported classification.

## Household survey

| Finding (n = 123 households) | Share |
| --- | --- |
| Rainfall in 2024 to 2025 was not enough for normal rice farming | 60.2% |
| 2025 felt hotter than 2024 | 68.3% |
| July was the most stressful month | 58.5% |
| Kept seeds from a previous harvest to replant | 61.0% |
| Delayed planting | 54.5% |
| Changed rice variety | 14.6% |
| Pumped water from wells or ponds | 8.9% |

Mean paddy yield fell by 29% from 2024 to 2025 (paired test, t = 13.6, p < 0.001), even though 2025 was the wettest year and had no drought by dVHI. Farmers attributed the losses to flash floods, pests and labour shortages, which a vegetation drought index cannot capture. This points to the need to combine the dVHI with flood (for example Sentinel-1 SAR) and other hazard information in an early-warning system.

## App views

The app has single, swipe and six-panel views, and Overview, Methodology and Results tabs. The six-panel view compares the dVHI, the exploratory pixel-α dVHI and the standard VHI with the pixel weight and the VCI and TCI correlation maps.

![Six-panel view](images/app_six_view.webp)

## Limitations

- The wet-season calibration rests on 19 valid monthly composites, so the confidence interval for α_wet is wide. The index itself is not sensitive to this (see the sensitivity result above).
- The dry-season calibration was not significant, so the index behaves like the standard VHI in the dry season.
- The survey gives community corroboration (perception and yield), not a formal accuracy assessment.
- A drought index does not capture floods, pests or labour constraints.

## Code

The Earth Engine script will be added to this repository.

## Citation

YAM Sarath, VET Savoeun, TUOT Sovannary, SAING Hay and HUOY Vannareth. dVHI-Cambodia: a 10 m, seasonally adaptive Vegetation Health Index for commune-scale drought monitoring. Manuscript in preparation.

## Authors

Department of Geography and Land Management, Royal University of Phnom Penh, Cambodia.

## Licence

Text, figures and map outputs are licensed under [CC BY 4.0](LICENSE). Basemap imagery in the app screenshots is from Google and remains subject to Google's terms. Survey results are shown only as totals for all households.
