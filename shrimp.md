[Home](index.html) | [About](about.html) | [Resume](resume.html) |
[Urban Trees](urban_trees.html) | [Fire Impacts](fire_impacts.html) |
[Shrimp Farm](shrimp.html) | [Cholera MAUP](cholera.html)


---

# Siting a Sustainable Shrimp Farm

**Tools:** ArcGIS Pro  
**Completed:** December 2026

![Suitability map showing optimal locations for a sustainable shrimp farm in the Gulf of Nicoya, Costa Rica](shrimp_farm.png)

## The question
Which areas are most suitable for siting a sustainable shrimp farm based on elevation, land cover, access, and water-related factors?

## Data
Five raster layers representing key criteria for shrimp aquaculture, including elevation/slope, land cover or land use, distance to roads or markets, and water-related variables. Each layer was provided as part of the assignment dataset.

## Method
I added the five input rasters to ArcGIS Pro and examined their values. I used the Reclassify tool to convert each layer to a common suitability scale, then combined the reclassified layers with the Raster Calculator to produce a final suitability surface. I symbolized the result to distinguish high-, medium-, and low-suitability areas and created a map layout with a title, legend, scale bar, and north arrow.

## A design choice I made and why
I used a sequential color scheme that moves from cooler colors (low suitability) to warmer colors (high suitability) so the best locations stand out clearly and are easy to interpret at a glance.

## A limitation of this map
The suitability scores are based only on the five provided raster layers. The map does not account for factors such as water quality, regulatory restrictions, or economic costs that would affect real-world site selection.

## What I would do differently
I would add a weighted overlay instead of a simple Raster Calculator sum so more important criteria (such as water access) could have greater influence on the final suitability score.

[Back to all projects](index.html)
