# Map explorer

The Map explorer shows one indicator at a time across Ghana's **260 districts** or **16 regions**, the way statistical offices present their data: as a coloured map, a sortable table or a ranking.

[Open the Map explorer](https://www.ghanaopendata.com/explorer.html){ .md-button .md-button--primary }

## Choosing what to see

| Control | What it does |
|---|---|
| **Indicator** | What to map, grouped by theme: land and boundaries, elections, settlements, roads, places, land cover, buildings and carbon |
| **Measure** | A total, a density (per km²), for land cover the share of the district's area, and for carbon tonnes or tonnes per hectare |
| **Level** | Districts or regions |
| **Area** | Zoom into one region and compare only its districts |
| **Release** | For indicators refreshed every month, the month to show (for carbon, the **Year**) |

Hover over a district to see its value; select it for its rank, a trend across releases, a link to its region profile and a button to open it in the GIS workspace.

## The indicators

| Theme | Indicators | Source |
|---|---|---|
| Land and boundaries | Area | OCHA Common Operational Dataset (2021) |
| Elections, 2024 | Constituencies, polling stations | Electoral Commission of Ghana |
| Settlements | Buildings | Overture Maps (OpenStreetMap, Google, Microsoft and others) |
| Roads | Road length, by class | Overture Maps (OpenStreetMap and others) |
| Places | Points of interest: health care, education, shopping, food, lodging and more | Overture Maps (Meta, Microsoft, Foursquare and others) |
| Land cover | Forest, cropland, grassland, built-up and more, as a share of area | Overture Maps, from ESA WorldCover satellite data |
| Carbon and forest carbon | Carbon in trees and vegetation, its change since 2015, carbon in forest lost, soil organic carbon (tonnes, tonnes per hectare) | ESA CCI Biomass, Hansen Global Forest Change, SoilGrids (ISRIC), GEDI |

The Overture figures are refreshed every month and earlier months are kept, so you can follow change over time. Each building, road or place is counted in the district that holds the centre of its outline.

### Carbon and forest carbon

The carbon indicators show how much carbon a district or region holds, and how it changes. Choose **Tonnes per hectare** to compare places of different sizes, or **Tonnes of carbon** for the total, and the **Year** to look back.

| Indicator | What it is | Years |
|---|---|---|
| Carbon in trees and vegetation (above ground) | Above-ground biomass from ESA's 100 m Biomass CCI maps (v6.0), as carbon | 2007, 2010, 2015 to 2022 |
| Change in vegetation carbon since 2015 | The year chosen minus 2015; negative where carbon was lost | 2015 to 2022 |
| Vegetation carbon in forest lost since 2015 | The 2015 vegetation carbon in the forest Hansen's Global Forest Change records as lost from 2016 up to the year chosen | 2016 to 2022 |
| Soil organic carbon (top 30 cm) | The stock predicted at 250 m by SoilGrids 2.0 (ISRIC) | One prediction |
| Vegetation carbon density, from space lidar (GEDI) | GEDI's 1 km gridded biomass (2019 to 2023), as carbon per hectare where it has observations: a second, independent estimate | One period |

Biomass is turned into carbon with the IPCC default carbon fraction for tropical forest, 0.47. The totals are computed in Google Earth Engine for each of the 260 districts and added up for the regions.

These are estimates: satellites estimate biomass and soil models predict carbon, they do not weigh every tree or sample every field. Differences between two single years of biomass maps are uncertain, so trust large changes and longer periods most, compare districts with that in mind, and keep the source and year with any figure you publish. The forest-loss figure is a first estimate of the carbon that clearing put at risk, not of the emissions themselves; Global Forest Watch publishes emissions by year and driver.

The values download with **Download CSV**, and **Open in GIS workspace** carries them as a styled layer. In the workspace, *Ghana Data › Carbon by District* opens the same maps. For an area of your own, use the [Earth Engine recipe](../gis/earth-engine.md#recipe-carbon-stock-and-change-for-a-custom-area).

### Water points (WASH)

Water points that ministries, NGOs and projects have shared through the [Water Point Data Exchange](https://www.waterpointdata.org/) (WPdx): boreholes, handpumps, standpipes, wells and small piped schemes, mapped by the Community Water and Sanitation Agency, Catholic Relief Services, Water4 and others. The portal reads every Ghana record each month, keeps the latest report of each point, and counts them per district and region.

| Indicator | What it is |
|---|---|
| Water points recorded | Points per district (or per km²); the points themselves are drawn on the map |
| Water points without water on the last visit | Points recorded as dry, broken or abandoned on their last visit |
| Water points with water on the last visit (%) | Of the points with a recorded status (at least 5) |
| Average year the water points were installed | Older networks need more repair |
| Water points reported in the past 5 years (%) | How fresh the records are |

Read these with care: a district holds only what organisations chose to share, so a low count can mean few records rather than few water points, and for many points the last visit was years ago. The full layer is on its [dataset page](https://www.ghanaopendata.com/dataset?id=wash-wpdx-water-points), where it downloads as GeoJSON.

## Points of interest on the map

Besides the coloured statistics, the map can show the places themselves: clinics, schools, cafés, shops, hotels, churches and mosques, bus stations and more, from Overture Maps.

- Open **Layers** on the map, select **Add layer** and add **Places**; then choose the groups you want under *Groups and filter*. Choosing a *Places* indicator turns its group on for you.
- Zoomed out, places are merged into rings. Each ring shows how many places it holds, and its colours show the mix of groups. Click a ring to zoom in.
- Once the view is about a degree across (roughly one district), each place appears as a coloured point. Hover over it, or tap it on a phone, for its name and type.
- The filter box under the groups finds places by name or type, for example *school*, *cafe*, *pharmacy* or *hotel*. It applies when you are zoomed in.

Only named places that Overture is reasonably confident about are drawn, so the map shows fewer places than the district counts, which include every open place.

## Buildings: four open sources side by side

The explorer compares four open sources of building footprints. They are kept apart, never merged, so you can see where they agree, where one is missing buildings, and what each knows about a building:

| Source | Who | What it adds |
|---|---|---|
| **OpenStreetMap** | Mapped by people | Type, levels, name, construction date, material and roof where someone recorded them |
| **Global Building Atlas** | Technical University of Munich | A height for every building, with its uncertainty, and where the footprint came from |
| **OpenBuildingMap** | GFZ Potsdam | Occupancy (residential, commercial, education...), storeys and floorspace |
| **GHS-OBAT** | Joint Research Centre | Construction period (before 1980 to 2010-2020), residential or not, height and compactness |

Choose an indicator from the *Buildings* groups: counts, footprint area, heights and storeys per district, **OpenStreetMap completeness** (OpenStreetMap buildings for every hundred in the Atlas), the share of buildings **built in each period**, the share that is **residential**, and the mix of **occupancy types**.

Add **Building footprints** from **Layers › Add layer**, then zoom in to street level and the footprints themselves appear. Under *Sources and colours* you can switch each source on or off and colour them by source, height, construction period, use or occupancy. Hover over a building, or tap it on a phone, for everything its source knows about it. Only the part of the map you are looking at is loaded, and only for the sources switched on, so it stays quick on a phone.

### 3D

Click **3D** in the map's tool column to tilt the map: the buildings rise to their heights and the ground follows the terrain. Drag to move; right-drag, or use two fingers, to tilt and turn; select a building, a place or a district for its details. The tools, the **Layers** panel and the legend stay available in 3D: switch sources, colour modes, the indicator, boundaries, places or the background map and the 3D map follows. The 3D button again lays the map flat.

**Photorealistic 3D (Google)**, under the basemaps in the Layers panel, adds Google's 3D city models where they exist. It runs on your own Google Maps Platform key with the Map Tiles API switched on: paste it once and it stays in your browser, sent only to Google, which bills your project after its free monthly allowance. Each time you switch it on counts as one session of up to three hours; switching it off and on again in the same visit reuses it. Outside the cities Google has modelled, you see flat imagery.

The construction period is an estimate from satellite records of when each place was first built up; its accuracy is about 40 % for buildings before 1980 and over 65 % after. Most buildings in OpenBuildingMap have no known occupancy.

!!! note "Read with care"
    Open map data is uneven: some districts are mapped in more detail than others, and listings of places depend on what partners have collected. A high count can mean more activity, or simply better mapping. The figures are a starting point for analysis, not official statistics.

## Finding a place

Type in the search box at the top of the map: regions, districts and capitals appear as you type, then towns, villages, streets and landmarks from OpenStreetMap. Pick one and the map flies there; and a district or region is selected, so its figures show. For a photo and the story of a place, use the **i** tool.

## Layers and basemaps

The **Layers** panel lists only what is on the map: the indicator, the boundaries, and any layer you have added. Each layer can be shown or hidden, and an added layer can be zoomed to, made more transparent or removed. **Add layer** opens the catalogue of everything that can go on the map (places, buildings, rivers and river basins, the maps rescued from data.gov.gh and more), with a search.

Under the layers, choose the basemap: **Light**, **Streets**, **Bright** or **Dark** (vector maps from OpenFreeMap, sharp at every zoom), **Satellite** or **OpenStreetMap**, and whether to show the basemap's labels. The map's own credit line names who drew the basemap; the sources of the data on the map are listed under it.

## About a place

Select the **i** button in the map's tool column, then select any point on the map: a card opens with a photo and a short description of the place from Wikipedia, the places around it, and links to read more on Wikipedia, search for it on Google, or open it in Google Maps or OpenStreetMap. Selecting a single place from the *Places* layer opens its card directly, and a right-click on the map does too. Only the point you chose is sent to Wikipedia, and only when you ask.

## How the map is drawn

On most computers and phones the map is drawn with WebGL (MapLibre GL, with deck.gl for 3D), which keeps zooming smooth with large layers, reads cloud-native files (PMTiles, Cloud Optimized GeoTIFF, 3D Tiles) in place, and shows buildings and terrain in 3D. On a browser without WebGL, in data-saver mode or on a 2G connection, the explorer draws a lighter version of the same map, with the same tools. Add `?engine=svg` to the address to see the lighter version anywhere.

## Taking the data further

- **Download CSV** saves exactly what you see (needs a free account).
- **Copy link to this view** gives a link that opens the explorer with the same selection.
- **Open in GIS workspace** opens the same map in the workspace: the districts or regions coloured with the explorer's classes, with **every indicator as an attribute**, plus the places you have switched on as point layers. From there you can restyle, query, join, buffer, or count points in polygons, and export the result. The workspace layer holds the latest monthly release.
- The full table, every district and every month, is the dataset *Ghana district statistics from Overture Maps* in the data browser.
