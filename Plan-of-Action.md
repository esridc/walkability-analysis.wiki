### Goal: 
Webpage displaying raster walkability map for DC with walk scores for selected point (click or geocoded address), neighborhood and city. Also displays relative % values.

### Rejected techniques:
1. Working with walkability intermediatory vector samples (time intensive)
2. Querying generated raster (Imagery server needed)

### Done:
Display raster map
Convert raster layer to points layer to get scores and add it to map
Get score for clicked point on the map
Geocode entered address and convert it to Feature layer
Get mean score for city

### To do (using JS API):
a. Find nearest point (point layer) to geocoded address using 'Find Nearest' tool
b. Filter neighborhood values of selected point
c. Compute neighborhood mean values
d. Compute relative % stats

### Time required for completion:
Do a,b,c,d using JS API - upto 3 days
Do a,b,c,d using Python API and render in JS - 1 day

### Next steps:
Phase 2 - Compute raster statistics without converting to vector. Explore landscape-modeler
Phase 3 - On demand (vector) analysis webpage:
1. Create service areas around requested point (clientside + serverside)
2. Intersect with available indicators (clientside + serverside)
3. Route to intersected indicators. (serverside)
4. Input routes to model and compute walkscore (serverside)
5. Display results 

### Time to complete Phases 2,3 - TBD