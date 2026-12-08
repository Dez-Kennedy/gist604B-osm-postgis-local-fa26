# Open Street Map (OSM) & PostGIS Spatial Analysis  

**Student:** Dez Kennedy  
**Course:** GIST 604B – Open Source GIS  
**Module 5:** OSM & PostGIS Spatial Analysis  
**University of Arizona** 

# Project Description
This project demonstrates working with OSM spatial data using PostgreSQL and PostGIS. It is used to set up an OSM PostGIS workflow, explore provided SQL queries, run spatial analysis in notebooks, and adapt the workflow to a new area of interest by creating different queries and visualizations. It focuses on accurate spatial measurements using the PostGIS geography type, as well as spatial joins, clipping, aggregation, and density calculations across multiple datasets. 

# Tools & Technologies
- OpenStreetMap
- Jupyter Notebook
- Docker Compose
   
# What I did
- Worked with OSM-derived spatial layers in a PostGIS workflow
- Used the PostGIS geography type for accurate spatial measurements
- Wrote and interpreted multi-table spatial SQL queries using joins, aggregations, and Common Table Expressions (CTEs)
- Ran SQL queries from Python notebooks and visualize results using GeoPandas
- Adapted an existing OSM PostGIS workflow to a new area of interest (Nebraska)

## How to View / Run
- `sql/arizona` and `sql/nebraska` both contain the sql scripts for this project
- Data is downloaded and prepared inside the Codespace environment and is not stored in this repository.
- The database runs in a separate PostGIS container using Docker.

## Repository Structure

    .
    ├── .devcontainer/
    │   ├── Dockerfile
    │   ├── docker-compose.yml
    │   └── devcontainer.json
    ├── notebooks/
    │   ├── setup_osm_postgis.ipynb
    │   └── osm_postgis_queries.ipynb
    ├── sql/
    │   └── arizona/
    │       ├── 01_osm_restaurant_distribution.sql
    │       ├── 02_osm_park_area_by_county.sql
    │       ├── 03_osm_restaurants_near_streets.sql
    │       ├── 04_osm_railway_density_by_county.sql
    │       └── 05_osm_county_amenity_synthesis.sql
    ├── sql/
    |   └── nebraska/
    |       ├── 01_osm_hotel_distribution.sql
    |       ├── 02_osm_park_area_by_county.sql
    |       └── 03_osm_hotels_near_streets.sql
    ├── src/
    │   └── setup_osm_postgis.py
    ├── pyproject.toml
    ├── uv.lock
    └── README.md
