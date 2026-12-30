# Climate and climate extremes

Two pages of the portal are about Ghana's climate. Both are under **Statistics** in the menu.

## Climate

[Climate](https://www.ghanaopendata.com/climate.html) shows rainfall, temperature, humidity, wind and more for Ghana, each region, the main river basins and each weather station, from station records (GHCN-Daily, GSOD) and gridded datasets (CPC Unified, GPCC, CHIRPS, CRU TS) side by side. Choose daily, monthly or yearly values, compare the sources, and download what you see.

### Land surface temperature

Under **Land surface (satellite)**, the page also shows the temperature of the ground surface by day and by night from MODIS (MOD11A2, 1 km, from 2000), for Ghana, each region, **every district** and the river basins at five levels of detail (HydroBASINS levels 4 to 8, from the Volta and its neighbours down to about 380 sub-basins). Choose the **kind of area**, then the district or basin; a small map shows where it is. Choose a district to see, for example, how much hotter Accra's ground gets than a forest district, which months are hottest, and whether it is warming. The charts: values over time (8-day, monthly or yearly), the month-by-year heatmap and the same as hexagons and as bubbles, departures from the usual month, stripes, box plots by month and by year, the shape of each year (violins), every value by year (strip plot), each year through the seasons with a smoothed curve per year, how often values occur through the year (binned scatter) and the values by month as ridges. The new views work for the other climate variables too.

Keep in mind:

- It is the temperature of the **surface** (soil, roofs, roads, canopy), not of the air. Bare ground and roofs run far hotter by day than a thermometer in the shade.
- The satellite sees the ground only when there is no cloud. An 8-day value counts when at least half of the area was clear; a month averages each pixel's clear views first. Rainy-season months have fewer clear days and lean warm.
- Districts smaller than a few square kilometres cover only a few 1 km pixels.

For a map of the same data over any dates, use the *Land surface temperature (MODIS)* layer on the [Earth Engine](https://www.ghanaopendata.com/earth-engine.html) page. The approach follows Mykola Kozyr's open-source *Land Surface Temperature - River Basins* app.

## Climate extremes

[Climate extremes](https://www.ghanaopendata.com/extremes.html) shows the indices of climate extremes computed with [Climpact](https://climpact-sci.org): hot days and warm nights, the hottest day and coldest night, heavy rain and the wettest days, the longest dry and wet spells, heatwaves and drought (SPI, SPEI), and more. They are the indices of the WMO's expert teams (ETCCDI and ET-SCI), so they can be compared with studies elsewhere.

For each index, at each station or for Ghana as a whole, the page shows:

- the index **over time**, with its **trend** per decade (Sen's slope) and whether it is significant (Mann-Kendall test, p < 0.05);
- a **map** of the trend at every station, and the trends **side by side** with their 95% range;
- **every station, every year**, as departures from each station's own average;
- **month by month**, for the indices that have monthly values;
- **climate stripes**;
- **all indices** at the place chosen, with their trends;
- **the station data** behind them: the days with data in each year, what quality control removed, and the breaks homogenisation adjusted.

### How the station records are prepared

The indices are only as good as the daily records behind them, so the records go through the steps climate scientists use before any index is computed:

1. **Records.** The portal uses all available years of daily rainfall and maximum and minimum temperatures from Ghana's [GHCN-Daily](https://www.ncei.noaa.gov/products/land-based-station/global-historical-climatology-network-daily) stations (NOAA NCEI). It leaves out values that failed NOAA's checks.

    The station list also shows three records shared through the University of Bonn's ZEF (bonndata). Each has its own entry and source. The Ghana Meteorological Services Department supplied the records for Sunyani (1974–2006) and Kumasi (1960–2005) ([Srivastava, 2023a](https://doi.org/10.60507/FK2/0NPWOS), [2023b](https://doi.org/10.60507/FK2/TQYQQS)). The Nyankpala record (1970–2010) comes from CSIR-SARI's station ([Srivastava, 2023c](https://doi.org/10.60507/FK2/G3IWLC)). Where a record has daily maximum and minimum temperatures, the page also shows temperature indices. With only one daily temperature it shows rainfall and drought indices.

    **How gaps are filled.** A shared record can also fill gaps in the GHCN-Daily series for the same station. The portal checks each variable separately and tries the shared record first.

    - **Shared record (ZEF).** The records must overlap on at least 100 days and agree on 80% or more of those days. At Sunyani and Kumasi, ZEF dates rain to the day it fell and GHCN-Daily to the following morning, when it was measured. Once the dates are aligned, the rainfall totals agree on about 90% of shared days.
    - **GSOD (NOAA NCEI).** For remaining gaps, the portal uses only whole-day rain totals and reported maximum and minimum temperatures from the same station. Rainfall must agree within 1 mm on at least 80% of shared days. For temperature, the median difference must be within 0.5 °C and at least 80% of shared days must agree within 1 °C.

    Open [Sunyani](https://www.ghanaopendata.com/extremes.html?i=prcptot&s=GHM00065439) or [Kumasi](https://www.ghanaopendata.com/extremes.html?i=prcptot&s=GHM00065442) and look under **Quality control → Gaps filled** for the counts by source and variable. At Kumasi, the shared record fills gaps in rainfall and minimum temperature. For maximum temperature, the two records agree too rarely to fill gaps.

2. **Quality control with Climpact.** Climpact's checks find outliers for the calendar month, values too large, days when the maximum is not above the minimum, the same value repeated, jumps from one day to the next and duplicated dates. Climpact lists these for a person to review; here fixed rules decide, the same for every station: temperature outliers, impossible values, a maximum not above the minimum, runs of six identical temperatures and jumps of 20 °C are removed. Heavy rain is kept, because heavy rain is real.
3. **Homogenisation with climatol.** A station moved, a new instrument or a new observer can shift a record. [climatol](https://climatol.eu) compares each station with its neighbours (the standard normal homogeneity test) on monthly values and finds such breaks. The adjustment at each break is then applied to the daily values, calendar month by calendar month, because the network is too sparse for climatol to homogenise daily values directly. Where no station reported in a month, grid points of CPC Unified serve as references. climatol's infilled values are not used.
4. **Indices with Climpact.** All of Climpact's indices, yearly and monthly. A year counts when no more than 15 of its days are missing, a month when no more than 3 are. Percentile indices use a 30-year base period, the one with the most data.

Ghana's average is the average of the stations' departures from their own base-period average, with that average added back, in years when at least three stations have a value, so stations joining or leaving do not cause jumps.

### What to keep in mind

- The Ghana Meteorological Agency's full archive is not published openly, so some regions and years have few stations or none.
- Some indices are always zero in Ghana's climate (frost days, ice days, nights below 2 °C). They are listed apart.
- Heatwave indices use Climpact's northern hemisphere season (May to September).
- The page is refreshed every month; the date is under each chart.

### Citing

Please cite the portal ([About](../about/index.md#how-to-cite)) and the tools and data: GHCN-Daily (Menne et al. 2012), GSOD (NOAA NCEI), Climpact (climpact-sci.org; the ETCCDI indices, Zhang et al. 2011) and climatol (Guijarro, climatol.eu).
