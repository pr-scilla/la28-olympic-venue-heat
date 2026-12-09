# Analyzing Peak Summer Heat Around 2028 Los Angeles Olympic Venues
## EDS 220 - Working With Environmental Datasets Final Project Task 2

## About

The Los Angeles 2028 Summer Olympic and Paralympic Games (LA28) will be held during peak summer heat in July and August. To keep athletes, spectators, and staff safe and comfortable, organizers will need to determine where heat mitigation measures are needed across Los Angeles' stadiums, arenas, and parks.

This analysis uses Landsat Collection 2 Level-2 surface temperature data to investigate how much venues vary in their general temperature relative to Los Angeles as a whole. Specifically, how many degrees above or below the Los Angeles urban area’s average temperature each LA28 venue is, on the same date.

## Repository Structure

```
la28-olympic-venue-heat
└─── README.md
└─── la28-peak-summer-heat-analysis.ipynb    # notebook containing analysis code
└───.gitignore                               
└─── data                                    # local folder containing data files for analysis (data/ added to .gitignore)
     └───la28-facilities.csv                 # LA28 venue data
     └───tl_2026_us_uac20                    # TIGER Census urban area data files
         └───tl_2026_us_uac20 shapefile
```

## Data Access

The **Landsat Collection 2 Level-2 surface temperature** asset (long-wave infrared band, `lwir11`) was accessed through the [Microsoft Planetary Computer STAC catalog](#references-and-data-sources) `landsat-c2-l2` collection. Refer to the STAC Search and Access Scene Raster sections of the `la28-peak-summer-heat-analysis.ipynb` notebook for access instructions.

The **2026 Urban Areas layer from the U.S. Census Bureau's TIGER/Line shapefiles** were accessed through the [TIGER/Line Shapefiles site](#references-and-data-sources) and saved locally to the `data` folder within the la28-olympic-venue-heat repository. To download the files, navigate to the [Web Interface link](https://www.census.gov/cgi-bin/geo/shapefiles/index.php), select 2026 from the Select year dropdown, select Urban Areas from the Select a layer type dropdown, then submit. On the next page, click [Download national file](https://www.census.gov/cgi-bin/geo/shapefiles/index.php?year=2026&layergroup=Urban+Areas).

A **2028 Los Angeles olympic facilities** .csv file was prepared by the EDS 220 instructing team and downloaded with permission from the [course shared data Google Drive](https://drive.google.com/drive/folders/1USqhiMLyN8GE05B8WJmHabviJGnmAsLP) on the [EDS 220 final project page](https://meds-eds-220.github.io/MEDS-eds-220-course/assignments/final-project.html). The file lists 19 official permanent on-land LA28 competition facilities from the official [LA28 venue list](#references-and-data-sources), cross-referenced with venue statuses on [Wikipedia](#references-and-data-sources). The `la28-facilities.csv` file was saved locally to the `data` folder within the la28-olympic-venue-heat repository.

## Contributors

Author: [Priscilla Pierce](https://github.com/pr-scilla)

## References and Data Sources

[EDS 220: Working with Environmental Datasets](https://meds-eds-220.github.io/MEDS-eds-220-course/) Instructor: Carmen Galaz García

LA28, “Venues,” LA28. 2026. Available: https://la28.org/en/games-plan/venues.html.

U.S. Census Bureau, “TIGER/Line Shapefiles: 2020 Census Urban Areas (2026).” U.S. Census Bureau, 2026. Available: https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html. [Accessed: December 3, 2026]

U.S. Geological Survey, “Landsat Collection 2 Level-2,” Microsoft Planetary Computer. 2026. doi: 10.5066/P9OGBGM6. Available: https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2. [Accessed: December 3, 2026]

Wikipedia contributors, “Venues of the 2028 Summer Olympics and Paralympics,” Wikipedia. 2026. Available: https://en.wikipedia.org/wiki/Venues_of_the_2028_Summer_Olympics_and_Paralympics.