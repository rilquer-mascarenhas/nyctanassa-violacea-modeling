## Project Documentation

This document reports information on this project (continuously
updated).

### Questions

-   Has the range of *Nyctanassa violacea* recently expanded into California?
-   If so, what are the possible drivers of this range expansion over time?

### Methods

#### eBird data

Data was downloaded from eBird on Oct 7 2026.

Data filtering and exploration is needed. We will filter data to standardize methodology and simultaneously visually explore the data to help guide decisions.

Some methodological filters we may want to use:

1) Locality type
2) Observation type
3) Effort in km and/or hour
4) Time of record (keep between 2000-2026)
5) Records with breeding information
6) Think about the age of individual recorded (juvenile vs adults). It's important to have information on both, but juveniles are easier to be misidentified (juveniles of different species look alike).

Some visual exploration we may want to have:

1) Temporal distribution of points over years (2000-2026)
2) Temporal distribution of points throughout the year (to visualize yearly migration and breeding seasons)
3) Mapping sampling effort based on number of observers, checklist, effort in km/h, etc.

[This tutorial](https://ebird.github.io/ebird-best-practices/) has several ideas and guidelines on estimating and modeling biological metrics from eBird data.

Step-by-step of analyzing eBird data (largely based on [Hochachka et al. 2023](https://doi.org/10.1093/ornithology/ukad035)):

1. Filtering data to region of interest: California, Baja California and Baja California Sur
2. Filter by time: interested in YCNH reports in Southern California from 2000-2026. Also interested in historical records for Baja CA
3. Use auk_unique() to merge shared checklists to one primary checklist (avoid duplicate reports)
4. Filter by checklist effort:
- Only include complete checklist—gets rid of some of the heterogeneity in observer effort that comes from citizen science data
- Only include “traveling” checklists, but also check data with “stationary” and data with only “stationary”
- Consider filtering by checklist duration (e.g. only include checklists with duration < 5 hrs), and traveling length (e.g. observers traveled up to 5 km)

#### Environmental predictors

- Climate (temperature and precipitation Patterns)
  - [Climate Data Store](https://cds.climate.copernicus.eu/datasets/insitu-gridded-observations-global-and-regional?tab=overview)
  - [CHELSA Monthly](https://www.chelsa-climate.org/datasets/chelsa_monthly)
  - [TerraClimate](https://www.climatologylab.org/terraclimate.html) from the [Climatology Lab](https://www.climatologylab.org/) at UC Merced
- Topography
  - [EarthEnv Topography](https://www.earthenv.org/topography)
- Land cover
  - [GISA](https://gee-community-catalog.org/projects/gisa/) (Global Impervious Surface Area)
  - [GUE](https://gee-community-catalog.org/projects/gue/) (Global Urban Extent)

Additional datasets:
- [EarthEnv](https://www.earthenv.org/) - didn't find much on temporal series of climate data
- [MODIS](https://lpdaac.usgs.gov/products/mcd12q1v006/) - lots can be derived from here, especially land use, but it might be harder to process than GISA

#### Statistical approach

- The first approach that comes to mind is to test models with different combinations of the predictors above, to get a best model to predict some metric of presence for the species. Depending on what metric we use, we will use different types of models. [This tutorial](https://ebird.github.io/ebird-best-practices/) has some notes on deriving estimates of and modeling presence/absence, encounter rate and relative abundance. A linear/logistic model (depending on the response) could be used. The tutorial cited seems to use random forest regression, which is another approach.
- Occupancy modeling through the R package [unmarked](https://doi.org/10.1111/2041-210X.14123) seems to be a standard and straightforward approach. The logic seems to be the same: we test how occupancy probability varies across different predictors. The utility of this package, however, is that it formalized the modeling approach, seems to account for all sorts of biases in the data, and allows for different types of models (single-season vs multi-season, with or without colonization/extinction dynamics).
- In any case, it sounds like the any of the modeling approaches above (either the more traditional linear/logistic models, or random forest regression, or baking them more formalling into an occupancy model package) are used primarily to detect **what variable (or combination of variables) is driving the occupancy probability of a species**. But the actual verification of whether those variables explain range expansion is done by **visualizing how those variables (or combination of those variables) have changed in space over time**. Almost like the workflow is: 1) model what variables drive the species occupancy; 2) explore how those variables have changed over space as a way to both explain and predict the species range.

A couple links we could use to guide our modeling with `unmarked`:
- [Wildlife Occupancy Modeling with unmarked in R: a guide](https://metricgate.com/blogs/occupancy-modeling-unmarked-r/)
- [Occupancy Sampling - single-season models](https://rpubs.com/subhasisharandhara/Single_Season_occupancymodel)
- James Petersonʻs Tutorials:
  - [Introduction to Occupancy Models in R](https://jamesepaterson.weebly.com/blog/introduction-to-occupancy-models-in-r)
  - [Model comparisons](https://jamesepaterson.weebly.com/blog/occupancy-models-in-r-part-2-model-comparisons)
  - [Dynamic Occupancy Models](https://jamesepaterson.weebly.com/blog/dynamic-occupancy-models-in-r)
