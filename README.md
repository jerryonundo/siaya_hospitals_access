# Spatial Assessment of Healthcare Accessibility in Siaya County, Kenya

## Project Overview

This project applies Geographic Information Systems (GIS) to assess the spatial accessibility of mapped healthcare facilities across the mainland portion of Siaya County, Kenya.

The analysis integrates healthcare facility locations, road-network data, ward boundaries and gridded population estimates to investigate how accessible mapped healthcare services are to the population. It demonstrates how geospatial techniques can support the identification of potential accessibility gaps and inform evidence-based healthcare planning.

## Objectives

- Map the spatial distribution of available healthcare facilities.
- Examine population distribution across the selected mainland wards.
- Assess healthcare accessibility using road-network distance thresholds.
- Estimate the population within and beyond a 5 km network distance of mapped healthcare facilities.
- Identify wards with comparatively lower levels of healthcare accessibility.

## Study Area

The study uses 30 mainland ward polygons derived from geoBoundaries ADM3 administrative boundaries.

Areas not represented by the selected ward polygons, including parts of Lake Victoria and its islands, are excluded from the population extraction and accessibility analysis. This is an important limitation when interpreting the results.

## Data and Sources

The project integrates the following spatial datasets:

| Dataset | Purpose |
|---|---|
| geoBoundaries ADM3 | Ward administrative boundaries |
| WorldPop population raster | Gridded population estimates |
| Kenya Health Facilities data | Healthcare facility locations |
| OpenStreetMap / road dataset | Road-network representation |

Dataset versions, access links and attribution details should be documented in the repository's data-source documentation.

## Methodology

The analysis was undertaken in QGIS, with selected raster processing operations performed using GDAL.

The principal workflow included:

1. Preparation and validation of the selected ward boundaries.
2. Reprojection of spatial datasets to **WGS 84 / UTM Zone 36N (EPSG:32636)**.
3. Reprojection and preparation of the population raster at 100 m resolution.
4. Compilation and validation of available healthcare facility locations.
5. Preparation and validation of the road network.
6. Generation of road-network distance zones using QNEAT3.
7. Assessment of accessibility at 5 km, 10 km, 15 km and 20 km thresholds.
8. Extraction and aggregation of population estimates within accessibility zones.
9. Calculation of ward-level accessibility indicators and preparation of thematic maps.

The analysis uses network distance rather than estimated travel time. The results should therefore be interpreted as distance-based accessibility estimates, not actual journey times.

## Key Results

- **30 wards** were included in the mainland analysis.
- **106 mapped healthcare facilities** were incorporated into the analysis.
- Every selected ward contained at least one mapped facility.
- Ward-level mapped facility counts ranged from **1 to 13**.
- The population represented by the selected ward polygons was approximately **1,149,787**.
- Approximately **895,928 people (77.92%)** were estimated to be within a 5 km road-network distance of mapped healthcare facilities.
- Approximately **253,859 people (22.08%)** were estimated to be beyond that 5 km threshold.

The county-level percentages above are population-weighted estimates for the selected mainland wards, not a complete estimate for every part of Siaya County.

## Maps and Outputs

### Healthcare Facility Distribution
![Healthcare Facilities](Maps/Health_facilities.png)
### Population Distribution
![Population Distribution](Maps/Population_distribution.png)

### Facility Counts by Ward
![Facility Counts](Maps/Mapped_Health_Facilities_by_Ward.png)

### Healthcare Accessibility
![Accessibility Maps](Maps/Siaya_Healthcare_Accessibility.png)

### Population Outside 5 km
![Population Outside 5 km](Maps/Population_outside_5KM_road.png)

## Project Documents

- [Final Report](Report/HEALTHCARE_ACCESSIBILITY_SIAYA.pdf)
- [Final Analytical Table](Results/Siaya_Final_Analytical_Table.csv)
- [Data Sources](Data/Documentation/DATA_SOURCES.md)
- [Project Workflow](Documentation/PROJECT_WORKFLOW.md)
## Limitations

The findings should be interpreted in light of the following limitations:

- **Facility inventory:** The 106 facilities represent locations available from the datasets obtained for this project. They should not be treated as a complete or independently verified inventory of all healthcare facilities in Siaya County.
- **Study-area coverage:** The analysis covers the 30 selected mainland wards. Areas not represented by these ward polygons, including islands in Lake Victoria, were excluded.
- **Administrative boundaries:** The county and ward boundary datasets were obtained from different sources and do not align perfectly. The discrepancy was retained and recognised as a data limitation rather than corrected through unsupported spatial adjustments.
- **Network representation:** The analysis is based on the available road network and distance thresholds. It does not incorporate traffic, road condition, transport availability or travel-time variations.
- **Population estimates:** Population values are derived from gridded estimates and spatial allocation. Minor differences may occur during raster reprojection and zonal aggregation.

## Tools and Technologies

- QGIS
- GDAL
- QNEAT3
- OpenStreetMap
- WorldPop
- geoBoundaries

## Repository Structure

```text
Siaya-Healthcare-Accessibility/
│
├── README.md
├── Report/
├── Maps/
├── Results/
├── Data/
│   ├── Sources/
│   └── Documentation/
├── QGIS/
└── Documentation/
```

## Project Significance

This project demonstrates the application of geospatial data integration, spatial analysis and cartographic techniques to a practical healthcare accessibility problem.

It highlights how GIS can help reveal spatial differences in access to mapped healthcare services and provide useful evidence for further investigation and planning.

---

**Project:** Spatial Assessment of Healthcare Accessibility in Siaya County, Kenya  
**Coordinate Reference System:** EPSG:32636  
**Primary Software:** QGIS
