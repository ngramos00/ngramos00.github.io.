[Home](index.html) | [About](about.html) | [Resume](resume.html) |
[Urban Trees](urban_trees.html) | [Fire Impacts](fire_impacts.html) |
[Shrimp Farm](shrimp.html) | [Cholera MAUP](cholera.html)


---

# Urban Tree Suitability in Vancouver

**Tools:** ArcGIS Online  
**Completed:** December 2026

![Map showing suitable areas for urban tree planting in Vancouver with colored zones and buffers](urban_tree_suitability.png..png)

## The question
Which areas in the study region are most suitable for new urban tree planting based on existing planting zones and street buffers?

## Data
- Planting area layers (DAPlantingArea_NGR, PlantingArea_NGR)
- Street buffer layer (StreetsBuffer_NGR)
- Existing tree points (Japantown trees)
- Basemap and open data sources: City of Vancouver Open Data, Esri, OpenStreetMap, and others

## Method
I combined existing planting area polygons with street buffer zones in ArcGIS Online. I symbolized the planting areas by suitability value ranges and overlaid tree buffers and existing tree locations to show where new trees could be added without conflicting with infrastructure.

## A design choice I made and why
I used a sequential color scheme (light to dark purple) for the planting suitability values so higher-value areas stand out clearly against the dark basemap, making it easier to see priority zones at a glance.

## A limitation of this map
The map shows suitability based on existing planting areas and buffers but does not include factors like soil conditions, underground utilities, or current canopy cover, so it cannot fully determine whether a site is actually plantable.

## What I would do differently
I would add a canopy cover or heat island layer and run a weighted suitability analysis so the map accounts for more environmental factors instead of relying mainly on existing planting polygons and buffers.

[Back to all projects](index.html)
