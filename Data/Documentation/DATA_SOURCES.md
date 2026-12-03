# Data Sources and Documentation

## 1. Administrative Boundaries
- **Dataset:** geoBoundaries ADM3
- **Use:** Delineation of the 30 selected mainland wards.
- **Limitation:** The selected ward boundaries do not cover all areas of Siaya County, including some Lake Victoria islands.

## 2. Population Data
- **Dataset:** WorldPop population raster (2026 dataset, subject to source metadata verification).
- **Use:** Estimation of ward population and population within accessibility zones.
- **Processing:** Reprojected to EPSG:32636 at 100 m resolution.

## 3. Healthcare Facilities
- **Dataset:** Compiled healthcare facility datasets, including the Kenya Health Facilities ArcGIS REST service (2020).
- **Use:** Mapping and accessibility analysis of 106 available facility locations.
- **Limitation:** The compiled dataset is not a complete or independently verified inventory.

## 4. Road Network
- **Dataset:** Kenya road network dataset, with available OpenStreetMap-derived information where applicable.
- **Use:** Network-distance accessibility analysis.
- **Processing:** Selected road classes retained; unsuitable pedestrian and minor road classes excluded.

## 5. Coordinate Reference System
- **Projected CRS:** WGS 84 / UTM Zone 36N
- **EPSG:** 32636

## 6. Attribution and Reproducibility
Original data providers retain ownership of their datasets. Users should consult the original sources for licensing, attribution and redistribution conditions before reusing the data.
