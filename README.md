# Marine Heatwaves (MHWs) Detection & Phytoplankton Response in the Black Sea

## Overview
This project develops an automated computational algorithm to identify extreme temperature events (Marine Heatwaves) in the Black Sea and quantifies the spatio-temporal response of phytoplankton (Chlorophyll-a concentration) to these thermal shocks over a 30-year period (1993–2023).

## Data Sources
Data was retrieved from the **Copernicus Marine Service (CMEMS).
**SST (Sea Surface Temperature):** High Resolution L4 SST (Daily resolution).
**Chl-a (Chlorophyll-a):** Ocean Colour Plankton L4 (Daily/Weekly resolution).

## Methodology
The algorithm strictly follows the international standard for MHW detection proposed by Hobday et al. (2016).
1. **Climatological Baseline:** Calculated average SST for each Day of Year (DOY) over 30 years, smoothed with an 11-day moving average window.
2. **MHW Detection:** Identified events where local SST exceeded the 90th percentile threshold for a minimum of 5 consecutive days. Metrics such as duration, max intensity, and cumulative intensity were extracted.
3. **Ecological Response (Time Lag):** Analyzed Chl-a anomalies not only during the heatwave but with a crucial 7 to 14-day time lag after the event to account for the biological response (phytoplankton bloom).

## Tech Stack
* **Python 3** (Jupyter Notebook)
* **Data Processing:** `xarray`, `pandas`, `numpy` 
* **Visualization:** `matplotlib` (Time-series analysis and Spatial Heatmaps)
