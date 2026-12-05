# padma-river-5km-buffer
# Padma River 5 km Buffer Analysis

## Objective
Find which districts fall within 5 km of the Padma River.

## Data
- District boundaries: GADM v4.1, Bangladesh (level 2 = district)
  https://gadm.org/download_country.html
- River layer: Bangladesh - Rivers (Global Map Initiative / LGED), via HDX
  https://data.humdata.org/dataset/0950e7df-b9eb-4fd3-b89c-a749fd8b69a1
- CRS used for analysis: EPSG:32646 (WGS 84 / UTM zone 46N)

## Method
1. Checked and reprojected layers to a metric CRS
2. Created 5 km buffer around the river
3. Selected the districts the buffer touches

## Resulthttps:
pabna_studyarea.jpg
## Tools
QGIS / ArcGIS

## Author
MD.MOhaimenul ISLAM TANVIR, Geography & Environmental Science, PUST
