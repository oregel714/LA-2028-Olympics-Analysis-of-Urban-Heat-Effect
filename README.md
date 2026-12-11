# LA 2028 Olympics Analysis of Urban Heat Effect Across Venues

### Purpose: 

This repository houses the code and visualizations for the analysis of the LA 2028 Olympic Games venues heat effect. 

### Repo Structure
```
LA-2028-Olympics-Analysis-of-Urban-Heat-Effect
├── .gitignore
├── data
│   ├── la28-facilities.csv
│   └── tl_2026_us_uac20
└── urban_heat.ipynb

```
### Authors:

Mark Oregel

### Datasets:

1. Landsat Collection 2 Level-2 Surface Temperature: Accessed through the Microsoft Planetary Computer STAC Catalog. Pixels are 30 meters, resampled from the thermal sensor's native 100 meter resolution.

2. Los Angeles Urban Area: Accessed through the United States Census Bureau TIGER/Line shapefiles website. Polygons represent densely developed territory used in conjunction with average temperature over tracts.

3. LA28 Facilities: Accessed through the official LA 2028 Olympic Games website with cross referencing from Wikipedia. CSV file with 19 permanent, on-land LA28 competition facilities in the LA area and their approximate coordinates. 

### References:
[1]
UCLA Luskin Center for Innovation, “UCLA teams up with USC and civic partners to cool the los angeles region.” UCLA Newsroom, July 16, 2025. Available: https://newsroom.ucla.edu/releases/ucla-usc-civic-partners-shade-los-angeles

[2]
U.S. Geological Survey, “Landsat Collection 2 Level-2,” Microsoft Planetary Computer. 2026. doi: 10.5066/P9OGBGM6. Available: https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2. [Accessed: Nov. 24, 2026]

[3]
U.S. Census Bureau, “TIGER/Line Shapefiles: 2020 Census Urban Areas (2026).” U.S. Census Bureau, 2026. Available: https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html. [Accessed: Nov. 24, 2026]

[4]
LA28, “Venues,” LA28. 2026. Available: https://la28.org/en/games-plan/venues.html. [Accessed: Nov. 24, 2026]

[5]
Wikipedia contributors, “Venues of the 2028 Summer Olympics and Paralympics,” Wikipedia. 2026. Available: https://en.wikipedia.org/wiki/Venues_of_the_2028_Summer_Olympics_and_Paralympics. [Accessed: Nov. 24, 2026]
