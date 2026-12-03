# Pleatpeak offline maps

Offline map packs for **Pleatpeak** (山褶), a hiking app for Taiwan. The app downloads these files; they are not meant to be browsed directly.

Each pack has three [PMTiles](https://docs.protomaps.com/pmtiles/) files:

| role | content |
|---|---|
| `base` | Vector tiles in the OpenMapTiles schema (z0–14) |
| `contours` | Contour lines from a 20 m DTM (z10–14), layer `contour` with `ele` and `idx` |
| `hillshade` | Raster hillshade (z8–13) |

Packs: all of Taiwan, plus Shei-Pa, Yushan, Taroko & Hehuan, Southern Cross-Island Highway & Jiaming Lake, Dawu, and the northern hills. The catalog the app reads is the `catalog.json` asset of the `catalog` release.

## Data sources and attribution

- Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the Open Database License (ODbL).
- Contours and hillshade are derived from the 20 m Digital Terrain Model of the Ministry of the Interior, Taiwan, used under the [Open Government Data License, version 1.0](https://data.gov.tw/license).
- Tiles generated with Planetiler, tippecanoe and GDAL.
