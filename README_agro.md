# AgroWatch

**Satellite-based cropland monitoring and next-month NDVI forecasting in Bangladesh**

AgroWatch is an end-to-end agricultural data science project that uses real satellite observations, geospatial processing, machine learning, and interactive visualizations to monitor cropland vegetation near Bogura, Bangladesh. The project runs entirely in Google Colab using Google Earth Engine and Python, without requiring a dedicated GPU or local application server.

## Project objective

Can historical satellite-derived vegetation measurements predict next month's mean cropland Normalized Difference Vegetation Index (NDVI) in known monitoring zones?

AgroWatch addresses this question by constructing a monthly satellite-derived dataset, comparing regression models against simple forecasting baselines, and highlighting zones with unusually low predicted vegetation greenness relative to their seasonal history. These flags are intended for exploratory monitoring, not automated crop disease diagnosis or yield prediction.

## Key features

- Real Sentinel-2 satellite data collected through Google Earth Engine.
- Cloud, shadow and non-cropland masking with monthly NDVI compositing.
- A 4 × 4 monitoring grid containing 16 geographic zones.
- Monthly data extraction with resumable caching and quality-control checks.
- Temporal feature engineering and one-month-ahead NDVI forecasting.
- Linear Regression and Random Forest models compared against naive baselines.
- Chronological validation and held-out testing rather than random data splitting.
- Interactive satellite maps, vegetation time series, model evaluation charts and zone-level forecast summaries.
- Exportable datasets, predictions, model artifacts, experiment metadata and HTML maps.

## Study area and configuration

| Parameter | Default value |
| --- | --- |
| Location | Near Bogura, Bangladesh |
| Latitude | 24.75° N to 24.83° N |
| Longitude | 89.20° E to 89.28° E |
| Monitoring grid | 4 × 4 (16 zones) |
| Requested observation period | January 2022 – November 2026 |
| Temporal resolution | Monthly |
| Regional sampling scale | 60 m |
| Native red/NIR band resolution | 10 m |
| Coordinate reference system | EPSG:32645 (UTM zone 45N) |
| Minimum valid cropland coverage | 50% |
| Minimum zone cropland fraction | 30% |

The full requested period contains 59 months and 944 potential zone-month observations before quality filtering. The corrected notebook excludes incomplete future/current months and allows the study area, time range and sampling parameters to be changed in Section 3.

## Data sources

| Dataset | Earth Engine collection | Purpose |
| --- | --- | --- |
| Sentinel-2 harmonized surface reflectance | `COPERNICUS/S2_SR_HARMONIZED` | Red, near-infrared, RGB imagery and scene classification |
| ESA WorldCover 2021 | `ESA/WorldCover/v200` | Identify cropland pixels (class 40) |

Data is retrieved directly from Earth Engine when the notebook is executed. No synthetic satellite measurements are substituted for missing observations.

## Methodology

```mermaid
flowchart TD
    A[Sentinel-2 imagery] --> B[Scene classification masking]
    B --> C[NDVI calculation]
    C --> D[Monthly median composites]
    W[ESA WorldCover 2021] --> E[Cropland masking and zonal statistics]
    D --> E
    E --> F[Monthly dataset and quality control]
    F --> G[Temporal feature engineering]
    G --> H[Chronological training and validation]
    H --> I[Held-out model evaluation]
    I --> J[Next-month NDVI forecast]
    J --> K[Interactive dashboard and results export]
```

### 1. Satellite preprocessing and NDVI

NDVI quantifies vegetation greenness using near-infrared and red reflectance:

$$
\mathrm{NDVI} = \frac{\mathrm{NIR} - \mathrm{Red}}{\mathrm{NIR} + \mathrm{Red}}
$$

Sentinel-2 band B8 provides near-infrared reflectance and B4 provides red reflectance. The notebook retains scene classification layer (SCL) classes 4 (vegetation), 5 (bare soil) and 6 (water), excluding other classes such as cloud and cloud shadow. Water is retained because flooding may be relevant in rice-growing regions.

NDVI is calculated for each observation, aggregated into pixel-wise monthly median composites, masked to cropland and averaged within each monitoring zone.

### 2. Quality control

The monthly panel retains a complete calendar for every zone, including missing observations. NDVI values are marked missing when valid cropland coverage is below 50%, cropland occupies less than 30% of the zone, or NDVI falls outside its theoretical range of −1 to 1. The feature engineering stage uses this cleaned dataset, not the unfiltered observations.

### 3. Feature engineering

For each zone, the model uses information available at month `t` to predict mean cropland NDVI at month `t+1`.

| Feature | Description |
| --- | --- |
| `NDVI` | Current month vegetation index |
| `ndvi_lag_1` | Previous month's NDVI |
| `ndvi_lag_2` | NDVI two months earlier |
| `ndvi_change` | Current NDVI minus previous month's NDVI |
| `month_sin`, `month_cos` | Cyclical encoding of the target month |
| `lat`, `lon` | Zone centroid coordinates |

A complete labeled training example requires three consecutive valid input months and a valid next-month target. Missing observations are not replaced with artificial values.

### 4. Model development and evaluation

| Method | Role |
| --- | --- |
| Persistence | Predict next month's NDVI using current month's NDVI |
| Linear Regression | Learned regression baseline |
| Random Forest Regressor | Nonlinear regression model (200 trees, maximum depth 8, minimum leaf size 3, seed 42) |
| Seasonal naive | Predict using observed NDVI from the same target month in the previous year |

The default chronological split is based on target dates:

- **Training:** target dates before January 2024.
- **Validation:** January–December 2024; select the method with the lowest validation MAE among persistence, Linear Regression and Random Forest.
- **Testing:** January 2025 onward; refit learned models on pre-2025 examples and evaluate one-month-ahead predictions using observed historical lags.

The seasonal naive baseline is evaluated separately on the common subset where last year's observation is available. It is not part of the validation-based method selection.

Evaluation metrics are Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), coefficient of determination (R²), and the number of evaluated samples. Lower MAE and RMSE indicate lower forecasting error; R² can be negative on held-out data.

### 5. Forecasting and monitoring dashboard

After evaluation, the selected learned model is refitted using all available labeled examples (or persistence is retained if selected). Forecasts are generated for the next month only for zones with three consecutive valid input observations at the common latest month.

The predicted NDVI is compared with the zone's historical median NDVI for the same calendar month. The dashboard categorizes each zone as follows:

| Status | Meaning |
| --- | --- |
| Review suggested | Predicted NDVI is at least 0.15 below the historical seasonal median, with sufficient history |
| No low-greenness flag | Forecast does not meet the low-greenness review threshold |
| Insufficient seasonal history | Fewer than three valid historical observations for the forecast calendar month |
| No forecast | Required recent input observations are missing |

The dashboard includes a color-coded forecast map, zone selection, historical NDVI, held-out predictions, next-month forecasts and zone-level MAE. The review threshold is a prototype heuristic rather than a scientifically validated crop stress threshold.

## Technology stack

| Component | Tools |
| --- | --- |
| Runtime | Python, Google Colab |
| Satellite data and geospatial computation | Google Earth Engine Python API |
| Data processing | pandas, NumPy |
| Machine learning | scikit-learn |
| Visualization | Matplotlib, Plotly, Folium |
| Interactive controls | ipywidgets, IPython |
| Model persistence | joblib |
| Optional persistent cache | Google Drive |


## Results and limitations

Model performance is generated from real observations when the notebook runs. No verified final MAE, RMSE, R² or winning model is reported in this README because final execution results have not been provided. The learned models should be assessed against persistence and seasonal naive forecasting rather than assumed to outperform them.

- NDVI measures vegetation greenness, not crop disease, crop yield or the cause of vegetation changes.
- The monitoring zones are geographic grid cells, not verified individual farms.
- The fixed 2021 cropland mask may not reflect subsequent land-cover changes.
- Cloud cover, monsoon conditions, flooding and harvest cycles can affect NDVI and availability of usable observations.
- Zone averages mix crop types and growth stages, and 60 m sampling limits field-level detail.
- Complete-case training may favor clearer months; the model has not been validated on unseen geographic regions or ground-truth crop health observations.

## Future work

- Incorporate rainfall, temperature and other environmental variables.
- Integrate Sentinel-1 radar data to improve monitoring during cloudy periods.
- Expand monitoring to additional agricultural regions and evaluate spatial generalization.
- Collect field-level observations to validate vegetation review flags.
- Evaluate additional forecasting methods and missing-data strategies against the existing baselines.

## References

- [Google Earth Engine: Python in Colab](https://developers.google.com/earth-engine/guides/python_install-colab)
- [Google Earth Engine: Sentinel-2 harmonized surface reflectance](https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S2_SR_HARMONIZED)
- [Google Earth Engine: ESA WorldCover 2021](https://developers.google.com/earth-engine/datasets/catalog/ESA_WorldCover_v200)
- [Google Earth Engine: computeFeatures](https://developers.google.com/earth-engine/apidocs/ee-data-computefeatures)

