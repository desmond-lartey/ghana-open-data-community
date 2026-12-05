# Releases

Ghana Open Data is archived on [Zenodo](https://zenodo.org) at every release of this repository, each with its own DOI under one concept DOI that always resolves to the latest version: [10.5281/zenodo.24791697](https://doi.org/10.5281/zenodo.24791697).

Releases are monthly for now, after the monthly data refreshes. The newest is at the top; the first section is the release note (`python scripts/zenodo_release.py --notes` in the portal repository prints it, and writes the Zenodo description from this file).

## Updated 2026-12-05

- Added **Climate extremes**: the Climpact indices of climate extremes (hot days, warm nights, heavy rain, dry spells, heatwaves, drought and more, ETCCDI and ET-SCI) at Ghana's GHCN-Daily weather stations and for Ghana as a whole, with their trends (Sen's slope, Mann-Kendall), a station map, trends side by side, every station every year, month by month and climate stripes
- Added GHCN-Daily station records **quality controlled with Climpact** (outliers, values too large, maximum not above minimum, repeated values, jumps) and **homogenised with climatol** (SNHT on monthly values, breaks applied to the daily series); the Climate page now shows these series
- Added the station data behind every index: days with data in each year, what quality control removed, the breaks homogenisation adjusted
- Added a citation file and this release history
- Updated the home page illustrations

## Updated 2026-12-03 (v1.0.0, [10.5281/zenodo.24791698](https://doi.org/10.5281/zenodo.24791698))

- Added **Climate**: rainfall, temperature, humidity, wind and more from weather stations (GHCN-Daily, GSOD) and gauge-based records (CPC, GPCC, CHIRPS, CRU TS) side by side, daily, monthly or yearly, for Ghana, its regions, river basins and stations
- Added **HDX data, charted**: Ghana's datasets on the Humanitarian Data Exchange read every week and drawn on their own pages and in Statistics
- Added **data rescued from data.gov.gh**: the datasets of Ghana's first government open data portal (2012), kept with their files, publishers' credit and charts
- Added **river basins and rivers**: HydroSHEDS basins (levels 4 to 12) and rivers on the Map explorer and in the GIS workspace
- Added rescued maps on their dataset pages, the Map explorer and the GIS workspace
- Updated download counting to include files kept elsewhere; links to other sites open in a new tab

## Updated 2026-11-30

- Added **buildings** from OpenStreetMap, the Global Building Atlas, OpenBuildingMap and GHS-OBAT side by side, with a 3D view and per-district figures
- Added **the portal in use**: visits, downloads and most used datasets, counted anonymously by country
- Added **places**, the **Map explorer** (260 districts and 16 regions), **electoral geography** (276 constituencies, 40,648 polling stations), **Share data** with DOI look-up and review, free accounts, Asante Twi and Ewe menus
- Updated statistics with IMF figures for the years the World Bank has not published yet; Earth Engine with fourteen datasets over Ghana
