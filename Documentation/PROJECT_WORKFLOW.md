# Siaya Healthcare Accessibility – Project Workflow

## 1. Project Preparation
- Created the QGIS project and organised raw, processed and output datasets.
- Selected the 30 mainland ward polygons for the study.
- Identified the boundary coverage limitations.

## 2. Spatial Data Preparation
- Reprojected datasets to EPSG:32636.
- Reprojected the population raster to 100 m resolution using GDAL.
- Prepared and validated the healthcare facility point dataset.
- Prepared and validated the road network.

## 3. Accessibility Analysis
- Generated road-network distance zones using QNEAT3.
- Assessed accessibility at 5 km, 10 km, 15 km and 20 km thresholds.
- Intersected accessibility zones with ward boundaries.
- Used zonal statistics to estimate population within accessibility zones.

## 4. Ward-Level Indicators
Prepared the final analytical table containing:
- `shapeName`
- `POP_sum`
- `FAC_COUNT`
- `ACC_5KM`
- `PCT_5KM`
- `POP_OUT_5KM`

## 5. Cartographic Outputs
Produced thematic maps showing:
- Healthcare facility distribution.
- Ward population distribution.
- Facility counts by ward.
- Accessibility at four distance thresholds.
- Estimated population outside 5 km network distance.

## 6. Validation and Limitations
- Checked geometry validity of the final accessibility zones.
- Validated road network geometries.
- Checked completeness of the final ward-level analytical table.
- Documented administrative boundary, facility inventory and study-area coverage limitations.

## 7. Software
- QGIS
- GDAL
- QNEAT3
