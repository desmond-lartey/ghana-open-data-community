# Releases

Ghana Open Data is archived on [Zenodo](https://zenodo.org) at every release of this repository, each with its own DOI under one concept DOI that always resolves to the latest version: [10.5281/zenodo.24791697](https://doi.org/10.5281/zenodo.24791697).

Releases are monthly for now, after the monthly data refreshes. The newest is at the top; the first section is the release note (`python scripts/zenodo_release.py --notes` in the portal repository prints it, and writes the Zenodo description from this file).

## Updated 2026-12-05

- Added **Climate extremes**: indices of climate extremes (hot days, warm nights, heavy rain, dry spells, heatwaves, drought and more) at every weather station and for Ghana as a whole, with their trends and significance, a station map, trends side by side, every station every year, month by month and climate stripes
- Added **station records prepared the way climate scientists do it**: quality control and homogenisation with standard open-source tools, run automatically every month, with the diagnostics kept for review; the Climate page now uses these series
- Added the data behind every index: days with data each year, what quality control removed and the breaks adjusted
- Added a citation file, a DOI and this release history

## Updated 2026-12-03 (v1.0.0, [10.5281/zenodo.24791698](https://doi.org/10.5281/zenodo.24791698))

- Added **Climate**: rainfall, temperature, humidity, wind and more from station records and gridded datasets side by side, daily, monthly or yearly, for the country, its regions, river basins and stations
- Added **partner data, charted**: datasets from partner registries read every week and drawn on their own pages and in Statistics
- Added **data rescue**: the datasets of a discontinued government open data portal, preserved with their files, credit and charts
- Added **river basins and rivers** on the Map explorer and in the GIS workspace, and rescued maps on their dataset pages
- Updated download counting to include files kept elsewhere; links to other sites open in a new tab

## Updated 2026-11-30

- Added **buildings** from four open sources side by side, with a 3D view and figures per district
- Added **the portal in use**: visits, downloads and most used datasets, counted anonymously by country
- Added **places**, the **Map explorer** for all districts and regions, **electoral geography**, **Share data** with DOI look-up and review, free accounts, and menus in Asante Twi and Ewe
- Updated statistics with the freshest figures available, and Earth Engine with fourteen datasets over Ghana
