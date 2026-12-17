# Climate change in Rzeszów (2005–2024): exploratory data analysis

Exploratory analysis of 20 years of hourly ERA5 reanalysis data (175,320 hours) for Rzeszów, a city in south-eastern Poland. The project looks at temperature, thermal seasons, snow cover, wind and precipitation, starting from the raw GRIB files.

**Tools:** Python, pandas, NumPy, xarray, cfgrib, Matplotlib, seaborn, Jupyter

## Key findings

- **Temperature:** the mean annual temperature rose by about 0.9°C per decade. 2010 was the coldest year (about 8.4°C) and 2024 the warmest (about 11.5°C).
- **Thermal summer** lengthened by almost 12 days per decade: it starts earlier and ends later.
- **Thermal winter** shortened by about 13 days per decade, mostly because it ends earlier (by about 17 days per decade).
- **Snow:** the number of days with snow cover fell from about 65 to about 30 per year (trend line). The snowiest year was 2010 (more than 100 days), the least snowy 2020 (fewer than 10 days).
- **Wind:** the annual mean wind speed is stable (3.3–3.7 m/s). Winter is the windiest season and summer the calmest, and the contrast between them is growing. Westerly, south-westerly and southerly winds account for about 52% of all hours.
- **Precipitation:** there is no clear trend, but year-to-year variability is large, from about 720 mm in the drought year 2015 to almost 1,200 mm in the flood year 2010.

## Data and methodology

- **Source:** ERA5 hourly reanalysis from the Copernicus Climate Data Store, for a single point representing Rzeszów (50.03° N, 21.99° E).
- **Period:** January 2005 – December 2024 (175,320 hourly records).
- **Processing:** hourly data aggregated to daily, monthly and annual values; units converted to standard meteorological units.
- **Variables:**
  - `t2m` – air temperature at 2 m [°C]
  - `tp` – total precipitation (rain + snow) [mm]
  - `sd` – snow cover expressed as snow water equivalent [cm]
  - `u10`, `v10` – wind components at 10 m [m/s], used to derive wind speed and direction

## Notebooks

- [`01_preprocessing.ipynb`](01_preprocessing.ipynb) reads ten GRIB files (two years each) with cfgrib, merges them into one hourly time series for 2005–2024 and saves it as `data/rzeszow_data_clean.csv`. The merged series is complete, with no missing hours.
- [`02_eda.ipynb`](02_eda.ipynb) contains the analysis, the key findings and the limitations.

## Limitations

- 20 years is a short period for climate analysis, and the trends are linear fits that were not tested for statistical significance.
- ERA5 values represent a grid cell of about 28 × 18 km, not a weather station. Temperature agrees well with the IMGW station Rzeszów-Jasionka, but precipitation is overestimated by about 50%.
- Snow is described by its water equivalent, not by the actual snow depth.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook
```

`02_eda.ipynb` runs on the included `data/rzeszow_data_clean.csv`. To rebuild the CSV, put the GRIB files (`rzeszow111.grib` … `rzeszow1110.grib`) in the `data/` folder and run `01_preprocessing.ipynb`.

```
├── 01_preprocessing.ipynb
├── 02_eda.ipynb
└── data/
    ├── rzeszow111.grib … rzeszow1110.grib   (not tracked by git)
    └── rzeszow_data_clean.csv
```

### Getting the raw data

The GRIB files were downloaded from the [Climate Data Store](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels) (free account required), dataset *ERA5 hourly data on single levels from 1940 to present*:

- product type: reanalysis
- variables: 10m u-component of wind, 10m v-component of wind, 2m temperature, snow depth, total precipitation
- years 2005–2024, two years per file; all months, days and hours
- area: a single point at 50.03° N, 21.99° E
- format: GRIB

## Data source

Generated using Copernicus Climate Change Service information (2026). Neither the European Commission nor ECMWF is responsible for any use that may be made of the Copernicus information or data it contains.

Hersbach, H. et al. (2023): *ERA5 hourly data on single levels from 1940 to present.* Copernicus Climate Change Service (C3S) Climate Data Store (CDS). DOI: [10.24381/cds.adbb2d47](https://doi.org/10.24381/cds.adbb2d47)

The code is released under the MIT licence. The data in this repository are derived from ERA5 and remain subject to the Copernicus licence (CC BY 4.0).

## Author

Karolina Kawa, Data Engineering and Analysis, AGH University of Krakow
