# For developers

Everything on the portal has a stable web address. The portal's **Developers** page has the full list of files and copy-and-paste examples.

## Files

```text
https://www.ghanaopendata.com/data/reference/gha_admin0.geojson     national border
https://www.ghanaopendata.com/data/reference/gha_admin1.geojson     16 regions
https://www.ghanaopendata.com/data/reference/gha_admin2.geojson     260 districts
https://www.ghanaopendata.com/data/reference/gha_admincapitals.geojson
```

## National indicators

```text
GET https://www.ghanaopendata.com/api/series?code=NY.GDP.MKTP.KD.ZG&countries=GHA,NGA
```

Each point is `[year, value]`, with `"imf"` as a third element where the figure comes from the IMF.

=== "Python"

    ```python
    import geopandas as gpd, requests

    districts = gpd.read_file("https://www.ghanaopendata.com/data/reference/gha_admin2.geojson")
    series = requests.get("https://www.ghanaopendata.com/api/series",
                          params={"code": "SP.POP.TOTL", "countries": "GHA"}).json()
    ```

=== "R"

    ```r
    library(sf); library(jsonlite)
    districts <- st_read("https://www.ghanaopendata.com/data/reference/gha_admin2.geojson")
    series <- fromJSON("https://www.ghanaopendata.com/api/series?code=SP.POP.TOTL&countries=GHA")
    ```

=== "DuckDB"

    ```sql
    INSTALL spatial; LOAD spatial;
    SELECT adm1_name, count(*) FROM ST_Read('https://www.ghanaopendata.com/data/reference/gha_admin2.geojson') GROUP BY 1;
    ```

## Connect an AI assistant (MCP)

The portal is also a [Model Context Protocol](https://modelcontextprotocol.io/) server, so an AI assistant can find and read its data for you, even if you do not know what the portal holds:

```
https://www.ghanaopendata.com/api/mcp
```

- **Claude** (web or desktop): Settings › Connectors › Add custom connector, and paste the address.
- **Claude Code**: `claude mcp add --transport http ghana-open-data https://www.ghanaopendata.com/api/mcp`
- **Other clients** (ChatGPT, Cursor, VS Code, your own agent): add it as a remote MCP server over streamable HTTP.

No key and no account are needed, and it is read-only: it reads the same public files as the pages. Its tools:

| Tool | What it does |
|---|---|
| `portal_guide` | What the portal holds and how each analysis is done (carbon, water points, climate rules, extremes, licences) |
| `search_datasets`, `get_dataset` | Find datasets by topic; read one, with its licence, files and a preview |
| `list_map_indicators`, `get_indicator_values` | The Map explorer's indicators, and their values for every district or region, ranked |
| `get_place` | A district or region by name or p-code, with every value the portal has for it |
| `climate_series` | Rainfall, temperature, land surface temperature and more, for any area and source |
| `national_indicators` | Ghana's national statistics with peer countries |
| `read_docs` | These pages, as text |

Try asking: *"Which districts in the Northern Region have the fewest working water points?"*, *"How has daytime land surface temperature changed in Tamale since 2001?"* or *"Find datasets on health facilities and tell me their licences."* The assistant should name the producer and licence of each figure, as the portal does.

## Linking to a map

Any page can open the GIS workspace on a given map. The portal's Developers page builds such links; the parameters are `layers`, `eo` (a satellite layer), `bbox`, `date` and `title`.
