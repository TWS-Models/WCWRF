# WCWRF — West Coast and Northeast Pacific WRF Forecast Model

WCWRF is a regional numerical weather prediction project built around the **Weather Research and Forecasting (WRF) model, Advanced Research WRF (ARW) core**. The workflow uses the **WRF Preprocessing System (WPS)** to prepare NOAA GFS initial and lateral-boundary conditions, then runs WRF over a broad West Coast and Northeast Pacific domain.

## Model configuration

- **Forecast model:** WRF-ARW
- **Preprocessing:** WPS (Geogrid, Ungrib, and Metgrid)
- **Domain:** Rectangular projected domain covering the Northeast Pacific and western North America, approximately 160°W–115°W and 20°N–55°N
- **Map projection:** Lambert Conformal Conic
- **Horizontal grid spacing:** 12 km
- **Grid dimensions:** 411 × 319 horizontal points
- **Projected grid footprint:** approximately 4,914 × 3,815 km
- **Vertical levels:** 45
- **Time step:** 42 seconds
- **Initial conditions and lateral boundaries:** NOAA GFS 0.25° GRIB2
- **Boundary update interval:** 3 hours
- **Forecast length:** 48 hours by default (up to 168)
- **Forecast length:** 24 hours (00/06/12/18Z) or 18 hours (03/09/15/21Z)

The map projection uses standard parallels at 30°N and 60°N, with its central longitude at 140°W and domain-center reference point near 136.82°W, 39.52°N. The domain is a true rectangular Lambert grid; the geographic limits above describe its approximate footprint rather than curved coast-following boundaries. The GFS subset is padded to approximately 179°W–100°W and 18°N–56°N to cover the full projected rectangle and its lateral boundary zone.

## Forecast schedule

GitHub Actions is configured to start a forecast eight times daily:

| UTC cycle | Forecast length |
| --- | ---: |
| 00Z | 48 hours |
| 06Z | 48 hours |
| 12Z | 48 hours |
| 18Z | 48 hours |

Each scheduled run selects an available GFS cycle, downloads the required 3-hourly files from forecast hour 000 through 048, preprocesses the data, and runs WRF. The workflow can also be started manually from the **Actions** tab; manual runs support selecting a cycle and forecast length.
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
5. Choose the forecast length. The default is **48 hours**.
5. Choose the forecast length. The default, **auto**, picks 24 or 18 hours from the cycle.
6. Start the workflow and monitor its job logs.

## Important computational note

The 411 × 319 grid contains approximately 131,000 horizontal grid points. Runtime, memory use, and forecast completion at 12-km spacing have not yet been measured. A successful build or workflow dispatch does not guarantee that the full seven-day integration will fit within GitHub-hosted runner limits.
The 703 × 546 grid contains approximately 384,000 horizontal grid points. A forecast at 7-km spacing is substantially more computationally demanding than the previous 15-km configuration. The current GitHub Actions runner and four MPI tasks are retained as an initial execution setup, but runtime, memory use, and forecast completion must be measured. A successful build or workflow dispatch does not guarantee that the integration will fit within GitHub-hosted runner limits.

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
