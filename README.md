# Coastal Flood Exposure and Sea-Level Rise Analysis | Norfolk, UK

## Project overview

MSc dissertation completed at the University of Leicester in 2026.

This research developed a GIS-based coastal flood screening framework to assess landscape inundation, population exposure, buildings and critical infrastructure under different sea-level rise scenarios in Norfolk, UK.

## Data and methodology

- Study area covering approximately 5,384 km².
- Six inundation scenarios combining three sea-level rise thresholds (0.5 m, 1 m and 2 m) and two terrain models.
- Comparison of 2 m LiDAR and 50 m OS Terrain data.
- Coastal connectivity modelling using an elevation-threshold approach.
- Population exposure assessment using Census OA, LSOA and WorldPop 100 m data.
- Spatial analysis of 354,744 building footprints.
- Critical infrastructure and socioeconomic deprivation analysis using IMD 2025.
- Statistical analysis using Spearman rank correlation, Monte Carlo permutation testing and False Discovery Rate correction.
- Data validation, quality assurance and sensitivity analysis.

## Key results

| Sea-level rise threshold | LiDAR 2 m inundation | OS Terrain 50 inundation | Estimated population exposure (LiDAR 2 m, OA method) |
|---|---:|---:|---:|
| 0.5 m | 19.02 km² | 314.44 km² | 1,016 |
| 1.0 m | 175.53 km² | 464.58 km² | 9,511 |
| 2.0 m | 270.92 km² | 655.87 km² | 28,561 |

The results demonstrate substantial sensitivity to terrain and population representation, highlighting the importance of dataset selection when assessing coastal flood exposure.

These scenarios indicate conditional exposure rather than flood probabilities, predicted damage or exact future inundation.

## Spatial analysis outputs

### Coastal flood extent

![Coastal flood extent](maps/flood-extent-lidar.png)

### Terrain model sensitivity

![Terrain model comparison](maps/terrain-model-comparison.png)

### Population exposure

![Population exposure](maps/population-exposure.png)

### Socioeconomic vulnerability

![Exposure and vulnerability profile](maps/exposure-vulnerability-profile.png)

## Data sources and attribution

- Environment Agency — LiDAR Composite DTM (2 m).
- Ordnance Survey — OS Terrain 50, tidal-water features and coastline data.
- Office for National Statistics — Census 2021 and administrative boundaries.
- WorldPop — 100 m constrained population estimates (R2025A v1).
- Ministry of Housing, Communities and Local Government — English Indices of Deprivation 2025.

Contains OS data © Crown copyright and database right 2026.

© Environment Agency copyright and/or database right 2022. All rights reserved.

WorldPop: Bondarenko et al. (2025), [DOI: 10.5258/SOTON/WP00839](https://doi.org/10.5258/SOTON/WP00839).

The maps present academic research outputs produced using ArcGIS Pro. They are intended for comparative flood exposure analysis, not operational flood forecasting.

Third-party datasets and basemaps remain subject to their respective licensing conditions.

## Technical skills

- ArcGIS Pro
- Python and Jupyter Notebook
- Raster and vector geoprocessing
- Spatial data integration and validation
- LiDAR and digital terrain modelling
- Spatial overlay and exposure assessment
- Statistical analysis
- Environmental risk assessment
- Cartography and data visualisation

## Professional applications

- Climate change adaptation
- Coastal flood risk screening
- Environmental consultancy
- Urban and infrastructure planning
- Geospatial decision support

## Author

David Eugenio Ramos

MSc Data Science Geospatial
University of Leicester | 2026
