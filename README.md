# sar_deforestation_alert
Repo for SAR-based automatic deforestation alert
# SAR Deforestation Alert

Automatic deforestation alerts from a time series of **Sentinel-1 dual-polarimetric (VV+VH) SAR** imagery, using a polarimetric (PolSAR) approach built on the [`polsarpro`](https://github.com/satim-co/PolSARpro) Python package.

> **Status:** work in progress. The workflow below describes the intended pipeline. Scripts will be added and documented in the [Scripts](#scripts) section as they are developed.

## Workflow overview

```
1. Data acquisition
   Sentinel-1 IW SLC (VV+VH), same orbit and relative orbit number
        │
        ▼
2. Pre-processing (SNAP)
   split → orbit file → calibration → coregistration → deburst
   → C2 covariance matrix → multilook → terrain correction
   → export NetCDF-BEAM
        │
        ▼
3. Polarimetric processing (polsarpro)
   read C2 → speckle filter → H/A/α and other dual-pol features
        │
        ▼
4. Time-series stack & baseline
   co-registered feature stack, stable-forest reference
        │
        ▼
5. Change detection
   compare each new acquisition against the baseline
        │
        ▼
6. Alert generation
   threshold → forest mask → noise removal → temporal confirmation
        │
        ▼
7. Validation & output
   alert raster / polygons, accuracy assessment
```
