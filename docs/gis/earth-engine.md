# Earth Engine

The Earth Engine connector draws Google Earth Engine datasets over Ghana with **your own** Earth Engine account, and opens them in the GIS workspace under Ghana's boundaries.

## What you need

- A free Ghana Open Data account.
- A Google account registered for Earth Engine, and a Cloud project (for example `ee-yourname`). Registration is free for non-commercial and research use at [code.earthengine.google.com/register](https://code.earthengine.google.com/register).

## Step by step

1. Open **Tools › Earth Engine** (or **Earth Engine** in the workspace's Ghana Open Data group).
2. Type your Cloud project and press **Sign in with Google**. Approve read-only access to Earth Engine. A warning that Google hasn't verified the app may appear while the site is being verified: choose **Continue**.
3. Choose a dataset and press **Draw**. Dates and the clip to Ghana's border apply to all of them.
4. Look at the preview, then press **Open in GIS workspace**.

![Earth Engine land cover over Ghana](../assets/screenshots/earth-engine-land-cover.png){ .gh-shot }

![The same layer in the workspace](../assets/screenshots/workspace-land-cover.png){ .gh-shot }

## Datasets ready to draw

Cloud-free Sentinel-2, ESA WorldCover land cover, Dynamic World land use, Copernicus elevation, CHIRPS rainfall, Hansen forest loss, ESA CCI above-ground biomass, GEDI above-ground biomass, SoilGrids soil organic carbon, JRC surface water, WorldPop population, GHSL built-up surface, VIIRS night lights, MODIS burned area, Landsat surface temperature, HydroSHEDS river basins and urban boundaries. Any other Earth Engine asset can be drawn by its id.

## Pictures and values

The map layer is a picture, made for looking. To analyse the numbers behind it (elevation in metres, people per cell, rainfall in millimetres), use **Open values in GIS workspace** or **Download GeoTIFF** under the preview: they give the real values, clipped to Ghana, which the workspace's raster tools (zonal statistics, reclassify, raster calculator) work on, as do QGIS, R and Python. See [Analysis-ready data](analysis-ready.md).

## Recipe: carbon stock and change for a custom area

The Map explorer's carbon indicators are computed per district. For any other area (a forest reserve, a catchment, a farm), paste this into the [Earth Engine Code Editor](https://code.earthengine.google.com): it totals the carbon in vegetation and soil, the change in vegetation carbon between two years, and the carbon in forest lost, with the same sources and carbon fraction as the explorer.

```js
// Draw an area in the Code Editor; it is imported as a geometry called "geometry".
var aoi = geometry;
var yearA = 2015;
var yearB = 2022;            // CCI Biomass years: 2007, 2010, 2015 to 2022
var carbonFraction = 0.47;   // IPCC 2006 default, tropical forest

// Above-ground biomass for a CCI year (Mg/ha, the same as tonnes/ha), as carbon.
var carbon = function (year) {
  return ee.Image('ESA/CCI/Above_Ground_Biomass/V6_0/' + year).select('agb')
    .multiply(carbonFraction);
};
var carbonA = carbon(yearA);
var carbonB = carbon(yearB);
var change = carbonB.subtract(carbonA);   // tonnes/ha; negative means loss

// Soil organic carbon stock, 0 to 30 cm (tonnes/ha), SoilGrids 2.0.
var soil = ee.Image('projects/soilgrids-isric/ocs_mean').select('ocs_0-30cm_mean');

// Total tonnes in the area: tonnes/ha x pixel area in hectares, summed.
var total = function (image) {
  return image.multiply(ee.Image.pixelArea()).divide(10000)
    .reduceRegion({ reducer: ee.Reducer.sum(), geometry: aoi, scale: 100,
                    maxPixels: 1e13, bestEffort: true });
};
print('Vegetation carbon, ' + yearA + ' (tonnes)', total(carbonA));
print('Vegetation carbon, ' + yearB + ' (tonnes)', total(carbonB));
print('Change, ' + yearA + ' to ' + yearB + ' (tonnes)', total(change));
print('Soil organic carbon, 0-30 cm (tonnes)', total(soil));

// Vegetation carbon (year A) in the forest Hansen records as lost after year A.
var lossyear = ee.Image('UMD/hansen/global_forest_change_2025_v1_13').select('lossyear');
var lost = lossyear.gt(yearA - 2000).and(lossyear.lte(yearB - 2000));
print('Vegetation carbon in forest lost, ' + (yearA + 1) + ' to ' + yearB + ' (tonnes)',
      total(carbonA.updateMask(lost)));

Map.centerObject(aoi, 10);
Map.addLayer(carbonB, { min: 0, max: 100, palette: ['white', 'green'] },
             'Vegetation carbon ' + yearB + ' (t/ha)');
Map.addLayer(change, { min: -30, max: 30, palette: ['red', 'white', 'green'] },
             'Change in vegetation carbon (t/ha)');
```

For a second estimate of vegetation carbon, use GEDI's 1 km gridded biomass, `ee.Image('LARSE/GEDI/GEDI04_B_002').select('MU')` (Mg/ha, 2019 to 2023), in place of a CCI year. SoilGrids is one prediction, so it gives the soil stock but not its change. The forest-loss line applies the year-A carbon density to Hansen's loss pixels: a first estimate of the carbon clearing put at risk. Year-to-year differences of biomass maps are uncertain; longer periods and larger areas are more reliable. Recipe contributed by Mr-Neutr0n.

!!! warning "Tiles expire"
    Earth Engine keeps a drawn layer's tiles for a limited time, usually some hours. Draw it again for a fresh layer, or download the values to keep them.
