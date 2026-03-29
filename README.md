# Marine Heatwaves (MHWs) Detection & Phytoplankton Response in the Black Sea

## Overview
[cite_start]This project develops an automated computational algorithm to identify extreme temperature events (Marine Heatwaves) in the Black Sea and quantifies the spatio-temporal response of phytoplankton (Chlorophyll-a concentration) to these thermal shocks over a 30-year period (1993–2023)[cite: 2, 3].

## Data Sources
[cite_start]Data was retrieved from the **Copernicus Marine Service (CMEMS)**[cite: 5]:
* [cite_start]**SST (Sea Surface Temperature):** High Resolution L4 SST (Daily resolution)[cite: 6].
* [cite_start]**Chl-a (Chlorophyll-a):** Ocean Colour Plankton L4 (Daily/Weekly resolution)[cite: 7].

## Methodology
The algorithm strictly follows the international standard for MHW detection proposed by Hobday et al. (2016) [cite_start][cite: 11, 12]:
1. [cite_start]**Climatological Baseline:** Calculated average SST for each Day of Year (DOY) over 30 years, smoothed with an 11-day moving average window[cite: 10, 11].
2. [cite_start]**MHW Detection:** Identified events where local SST exceeded the 90th percentile threshold for a minimum of 5 consecutive days[cite: 14, 15]. [cite_start]Metrics such as duration, max intensity, and cumulative intensity were extracted[cite: 16].
3. [cite_start]**Ecological Response (Time Lag):** Analyzed Chl-a anomalies not only during the heatwave but with a crucial 7 to 14-day time lag after the event to account for the biological response (phytoplankton bloom)[cite: 18, 19].

## Tech Stack
* [cite_start]**Python 3** (Jupyter Notebook) [cite: 23]
* [cite_start]**Data Processing:** `xarray`, `pandas`, `numpy` [cite: 23]
* [cite_start]**Visualization:** `matplotlib` (Time-series analysis and Spatial Heatmaps) [cite: 23, 25, 26]
