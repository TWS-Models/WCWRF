# WCWRF — West Coast and Northeast Pacific WRF Forecast Model

WCWRF is a regional numerical weather prediction project built around the **Weather Research and Forecasting (WRF) model, Advanced Research WRF (ARW) core**. The workflow uses the **WRF Preprocessing System (WPS)** to prepare NOAA GFS initial and lateral-boundary conditions, then runs WRF over a broad West Coast and Northeast Pacific domain.

## Model configuration

- **Forecast model:** WRF-ARW
- **Preprocessing:** WPS (Geogrid, Ungrib, and Metgrid)
- **Domain:** Southern and Central California coast and offshore Pacific, approximately 126.6°W–116.4°W and 31.5°N–36.6°N
- **Map projection:** Lambert Conformal Conic
- **Horizontal grid spacing:** 7 km
- **Grid dimensions:** 137 × 83 horizontal points
- **Projected grid footprint:** 952 × 574 km
- **Vertical levels:** 45
- **Time step:** 42 seconds
- **Initial conditions and lateral boundaries:** NOAA GFS 0.25° GRIB2
- **Boundary update interval:** 3 hours
- **Forecast length:** 24 hours (00/06/12/18Z) or 18 hours (03/09/15/21Z)

The map projection uses standard parallels at 30°N and 60°N, centered at 121.5°W, 34.03°N. The GFS subset covers 130°W–113°W and 29°N–39°N. Output is hourly.

## Forecast schedule

GitHub Actions is configured to start a forecast eight times daily:

| UTC cycle | Forecast length |
| --- | ---: |
| 00Z | 24 hours |
| 03Z | 18 hours |
| 06Z | 24 hours |
| 09Z | 18 hours |
| 12Z | 24 hours |
| 15Z | 18 hours |
| 18Z | 24 hours |
| 21Z | 18 hours |

Scheduled runs start 5 hours after the cycle time, download the required 3-hourly GFS files, preprocess them, and run WRF. The 03Z, 09Z, 15Z and 21Z cycles start from the GFS run 3 hours earlier. Manual runs support selecting a cycle and forecast length.

GitHub Actions scheduled workflows run from the repository's default branch. Actual start times can be delayed by GitHub Actions scheduling and runner availability.

## Forecast products

The project is intended to produce fields useful for West Coast and Pacific storm analysis, including:

- Composite reflectivity and precipitation
- 2-m temperature, dewpoint, and surface pressure
- 10-m and upper-level winds
- CAPE, CIN, helicity, and vertical velocity
- Frontal systems, atmospheric rivers, and narrow cold-frontal rainbands
- Terrain-driven precipitation and coastal convection

Available products depend on the variables written by the WRF history configuration and the post-processing scripts.

## Outputs and publishing

The workflow is designed to produce and publish:

- Forecast-hour plots and imagery
- Interactive map layers generated from WRF output
- Live run progress and available output files on the `live` branch
- Completed forecast website through GitHub Pages
- Downloadable run artifacts, including model output and logs

The live publisher can update the `live` branch while WRF is running. The completed website and artifacts are published by the workflow after the model run.

## Running the forecast manually

1. Open the repository's **Actions** tab.
2. Select **forecast**.
3. Choose **Run workflow**.
4. Optionally provide a GFS cycle in `YYYYMMDDHH` format.
5. Choose the forecast length. The default, **auto**, picks 24 or 18 hours from the cycle.
6. Start the workflow and monitor its job logs.

## Numeric frame data

While the model runs, PNG frames and gzipped JSON grids of their values are pushed to the `frames-wcwrf` branch of ModelData. See `scripts/publish_modeldata.py`.

## Main project components

- `.github/workflows/forecast.yml` — build, scheduled/manual execution, artifact upload, and Pages deployment
- `config/domain.env` — WRF domain and run settings
- `config/namelist.wps.template` — WPS configuration template
- `config/namelist.input.template` — WRF namelist template
- `scripts/gfs.sh` — GFS cycle selection and input downloads
- `scripts/run_forecast.sh` — WPS preprocessing and WRF execution
- `scripts/make_geo.sh` — static domain geography generation
- `scripts/publish_wrf_live.sh` — live output publishing
- `scripts/plot.py` and `scripts/tiles.py` — forecast visualization and map tile generation
- `web/` — forecast website pages

## Upstream references

- [WRF Model](https://github.com/wrf-model/WRF)
- [WRF documentation](https://www2.mmm.ucar.edu/wrf/users/)
- [WRF Preprocessing System (WPS)](https://github.com/wrf-model/WPS)
- [NOAA Global Forecast System (GFS)](https://www.ncei.noaa.gov/products/weather-climate-models/global-forecast)
