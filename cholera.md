[Home](index.html) | [About](about.html) | [Resume](resume.html) |
[Urban Trees](urban_trees.html) | [Fire Impacts](fire_impacts.html) |
[Shrimp Farm](shrimp.html) | [Cholera MAUP](cholera.html)

---

# John Snow’s 1854 Cholera Outbreak and the Modifiable Areal Unit Problem

**Tools:** ArcGIS Pro  
**Completed:** December 2026

![Three maps comparing cholera death points and two different polygon aggregations in Soho, London](cholera_maup.png)

## The question
How does aggregating the same cholera death points to different polygon boundaries change the apparent pattern and location of the outbreak?

## Data
- Georeferenced scan of John Snow’s original 1854 cholera map
- Point data of cholera deaths by household
- Two different sets of fictional administrative polygons
- Pump locations

## Method
I symbolized the death points with proportional symbols and labeled the pumps. I then used spatial joins to aggregate the same death points to two different polygon layers. I created a layout that displays the original points alongside both aggregations so the differences are easy to compare.

## A design choice I made and why
I placed the three maps side by side with a shared legend and a short explanatory note so viewers can immediately see how the same data produces different patterns depending on the boundaries used.

## A limitation of this map
The polygon boundaries are fictional and do not represent real historical administrative units, so the maps demonstrate the MAUP concept rather than a real-world policy conclusion.

## What I would do differently
I would add a third aggregation scheme or calculate a simple statistic (such as deaths per polygon) to more clearly quantify how much the results change between the different boundaries.

[Back to all projects](index.html)
