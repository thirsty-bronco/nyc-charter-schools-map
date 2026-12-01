# Charter schools in New York City

**Live map: https://thirsty-bronco.github.io/nyc-charter-schools-map/index.html**

An interactive map of every charter school site in the five boroughs: 425 sites, made up of 293 charter schools and 132 additional buildings those schools operate.

The whole map is one self-contained file, [`index.html`](index.html). The school data and borough outlines are stored inside it, so it also works if you download the file and open it directly.

## What you can do

- Search for a school by name, or enter an address or place to see the nearest schools with distances.
- Filter by borough, network and grades served.
- Click a site for its address, district, grades, enrollment and 2025-26 state test results.
- Switch between a light and a dark map.

## Data sources

| What | Source | Period |
|---|---|---|
| School sites and addresses | NYS Education Department, via the [NYS GIS "NYS Schools" service](https://services6.arcgis.com/EbVsqZ18sv1kVJ3k/arcgis/rest/services/NYS_Schools/FeatureServer/4) (Charter K-12 layer) | Retrieved December 2026 |
| State test results | [NYSED Report Card Database](https://data.nysed.gov/downloads.php) | School year 2025-26 |
| Grades served and enrollment | [NCES Public School Administrative Data](https://nces.ed.gov/opengis/rest/services/K12_School_Locations/EDGE_ADMINDATA_PUBLICSCH_2425/MapServer) | School year 2024-25 |
| Borough outlines | [NYC Department of City Planning](https://services5.arcgis.com/GfwWNkhOj9bNBqoJ/arcgis/rest/services/NYC_Borough_Boundary/FeatureServer/0) | Current |
| Address and place search | [NYC Planning GeoSearch](https://geosearch.planninglabs.nyc/) | Live lookup |
| Basemap | Esri Light Gray and Dark Gray Canvas | Live tiles |

Notes on how to read the data, including its known gaps, are in the map's "About this data" panel.
