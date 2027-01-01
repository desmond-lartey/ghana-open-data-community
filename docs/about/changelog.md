# Changelog

## December 2026

- **Places, photos and Photorealistic 3D**: select a place on the Map explorer for a nearby photo, its Wikipedia story, links to Google Maps and OpenStreetMap, and what else is nearby on Wikipedia. *Photorealistic 3D (Google)* in the Layers panel shows Google's 3D city models with your own Google Maps key, kept in your browser. See [Map explorer](../using/map-explorer.md).
- **Desmond can think**: questions with figures, rankings, comparisons or trends now get a reasoned answer from an AI model that works with the portal's own tools, with each lookup shown and the sources linked. Free for everyone with the portal's open model; or use your own key (Gemini and Groq keys are free), a model on your own computer, or the built-in answers. Two new tools compare two indicators across districts and measure a climate trend per decade. See [Desmond](../using/desmond.md#questions-that-need-thinking).
- **Water points**: every water point record shared for Ghana through the Water Point Data Exchange (CWSA, Catholic Relief Services, Water4 and others), cleaned and mapped, with five district indicators on the Map explorer (count, without water, % with water, average age, how recent). IRC's WASHCost survey of water and sanitation costs in Ghana is in the catalogue. See [Map explorer](../using/map-explorer.md#water-points-wash).
- **Connect an AI assistant**: the portal is now an MCP server at `https://www.ghanaopendata.com/api/mcp`, so Claude, ChatGPT and other assistants can search its datasets, read district values, climate series and national statistics, and explain how each analysis is done. See [For developers](../data/developers.md#connect-an-ai-assistant-mcp).
- **Land surface temperature**: day and night ground temperature from MODIS (1 km, from 2000) on the Climate page for Ghana, each region, every district and river basins at HydroBASINS levels 4 to 8 (about 530 basins), with violins, strip plots, a smoothed curve for each year, hexagons, bubbles, a binned scatter, the month-by-year heatmap, ridges, stripes and trends, and as a map layer for any dates on the Earth Engine page. See [Climate](../using/climate.md#land-surface-temperature).
- **Carbon and forest carbon**: carbon stored in trees and vegetation (ESA CCI Biomass, 2007 to 2022) and in the top 30 cm of soil (SoilGrids), its change since 2015, and the carbon in forest lost (Hansen Global Forest Change), per district and region on the Map explorer, in tonnes and tonnes per hectare, with GEDI's lidar estimate alongside. *Ghana Data › Carbon by District* in the GIS workspace opens them as coloured maps, and an Earth Engine recipe totals the same for any area you draw (recipe contributed by Mr-Neutr0n).
- **Collect in the field**: points, lines and areas with your phone's GPS, your own form and photos. Works without signal, syncs to your account, lets a team collect together, imports and exports GeoJSON, KML, GPX, CSV and shapefiles, and opens in the Map explorer. See [Collect in the field](../using/collect.md).
- **Your own files on the Map explorer**: Layers › Add layer › Your data opens a GeoJSON, KML, GPX, CSV or zipped shapefile from your device, kept in your browser.
- **Nature around you**: the species recorded around a place (GBIF), and a map of where records are missing. See [Nature around you](../using/nature.md).
- **Phones**: every page checked at phone size; long links no longer push pages sideways, table headings wrap, the month labels of charts shorten on small screens.

- **Research data from ZEF (University of Bonn)**: the datasets about Ghana on bonndata (daily climate records, soils, crops, vegetation, surveys, model maps) in the catalogue, with tables and charts, refreshed monthly.
- **Climate extremes: three more stations**: Sunyani 1974–2006 and Kumasi 1960–2005 (Ghana Meteorological Services Department) and Nyankpala 1970–2010 (CSIR-SARI), shared via ZEF, each as its own station.
- **Map explorer: search**: find a region, district, town, street or landmark and fly there.
- **Map explorer, drawn with WebGL**: the map under the explorer now uses MapLibre GL and deck.gl: smoother zooming, large layers, cloud-native files (PMTiles, Cloud Optimized GeoTIFF, 3D Tiles), and a 3D view of the same map with terrain. The tools, panels and legend are unchanged, and a lighter map remains for browsers without WebGL and slow connections.
- **About a place**: the **i** tool on the Map explorer opens a card with a photo, a summary and nearby places from Wikipedia, with links to Google and OpenStreetMap.
- **Climate extremes**: a new page with the Climpact indices of climate extremes (hot days, warm nights, heavy rain, dry spells, heatwaves, drought and more) at Ghana's weather stations and for Ghana as a whole, with the trend of each, a station map, trends side by side, every station every year, month by month, climate stripes, and the data behind them (days with data, what quality control removed, the breaks homogenisation adjusted).
- **Station records, cleaned the way climate scientists do it**: GHCN-Daily stations are now quality controlled with Climpact and homogenised with climatol before they are shown, on the Climate page too.
- **How to cite**: the portal has a DOI on Zenodo, with a new version at every monthly release; see [About](index.md).
- **HDX data, charted**: Ghana's datasets on the Humanitarian Data Exchange are read every week and drawn on their own pages: conflict events by month, World Bank indicators by year, food prices and more, with the values as a table, the original rows and CSV of what you see. Their series are also in Statistics, under "From datasets".
- **Rescued from data.gov.gh**: the datasets of Ghana's first government open data portal (Ghana Open Data Initiative, 2012), which is no longer maintained, are kept here with their files, credit to their publishers and charts of their tables.
- **Links to other sites** (sources, repositories, partners) open in a new tab.
- **Climate**: a new page with Ghana's rainfall, temperature, humidity, wind and more from weather stations (GHCN-Daily, GSOD) and gauge-based records (CPC, GPCC, CHIRPS, CRU TS) side by side, daily, monthly or yearly, for Ghana, each region, the main river basins and each station, with how the sources agree, a month-by-year heatmap, anomalies, climate stripes and distributions. Updated every month.
- **River basins and rivers**: HydroSHEDS basins (levels 4 to 12) and rivers on the Map explorer, under "More layers", and in the GIS workspace.
- **Rescued maps**: shapefiles and KML rescued from data.gov.gh show in a small map on their dataset page, on the Map explorer and in the GIS workspace.
- **Downloads** of files kept elsewhere (rescued copies, partners' files) now count in the usage figures.

## November 2026

- **Buildings**: footprints from OpenStreetMap, the Global Building Atlas, OpenBuildingMap and GHS-OBAT side by side on the Map explorer, with every attribute each source has (height, storeys, occupancy, construction period, use...), a 3D view, and per-district figures.
- **The portal in use**: a public page with visits, downloads, the most used datasets and a world map of the countries people come from; each dataset page shows its own views, downloads and countries. Counted anonymously, by country only.
- **Places on the map**: the Map explorer draws Overture's points of interest (clinics, schools, cafés, shops, hotels, places of worship, transport and more) by group: rings when zoomed out, single points with names when zoomed in, and a filter by name or type.
- **Open in GIS workspace** now carries the explorer's map: the coloured districts or regions with every indicator as an attribute, and the places shown.
- **Map explorer**: compare Ghana's 260 districts and 16 regions on a map, table or ranking: buildings, roads, places, land cover (from Overture Maps, refreshed monthly), constituencies and polling stations.
- **Electoral geography**: the 276 parliamentary constituencies and 40,648 polling stations of the 2024 general elections, from the Electoral Commission's list, each linked to its district. Download them as CSV or query them in the Data Lab.
- **Languages**: the portal's menus and buttons in Asante Twi and Ewe (drafts; English stays the default).
- **Share data**: a Zotero-style form for sharing datasets, with DOI look-up, any file format and review by the team.
- **Accounts**: free accounts for downloads and the analysis tools; browsing stays open.
- **Fresher figures**: the IMF fills the years the World Bank has not published yet; Ghana's datasets on HDX are listed live.
- **GIS workspace**: the Ghana Open Data group on the Home tab, styled Ghana maps, and the switch from MODIS to VIIRS imagery.
- **Earth Engine**: draw fourteen datasets over Ghana with your own account, and download their values as GeoTIFF.
- **Desmond**: the portal's guide, on every page.
- **Usage figures** on the home page, counted without cookies.
