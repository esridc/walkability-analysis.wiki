Our approach of estimating Walkability for a city broadly involves the following steps:

### 1. Generating a sample of points covering the entire city. 
The number of samples to overlay a city with is a function of the city size (area) and street density. Based on street coverage in each neighborhood, a stratified regular sampling is performed to ensure at least one sample in each neighborhood.

### 2. Create overlapping service areas around each sample point assuming a 10 min walk time.

### 3. Extract distances of sample point to each indicator intersecting the service area
A graph is generated with street segments, where weight of each edge is assumed to be the length (euclidian distance where not provided in the street dataset) of the street. Using path along streets, the shortest distance is calculated from the sample point to the intersecting facility indicator. Assuming average walk speed of 5 km/hr, walk times are computed for each of the distances

### 4. Configure parameters
In the vector community analysis setup, the user will be allowed to customize his analysis by modifying the following parameters:
* Facility Indicators required (from among grocery, hospital, school, transit) and degree of importance (see _Category Weight_)
* Desired number of indicators around
* Desired walk time

For the raster requisite analysis setup, following assumptions are made to generalize this analysis across the entire city.
* All 4 facility indicators are equally important (25% weight allocation)
* Desired number of each indicator within the service area = 1
* Walk time = 10 minutes


### 5. Compute walkability
Walk scores are computed based on individual weight values of the following derived variables:

_Category weight_ : Weights allocated based on degree of importance assigned by a user to each facility indicator. Eg. If a user picks indicators grocery, transit and school with weights 0.5, 0.2, 0.3 respectively those will be the base category weights that will be influenced by the other weight values below. All category weights must add up to 1, with a preset 0.25 weight for each indicator in the raster version of this analysis.

_Distance weight_ : Points within 1 minute will always have distance weight 1, while points within 9-10 minutes (for raster) will always have weight 0.5 (i.e., assuming that walking 1 minute is always considered twice as advantageous as walking the maximum walkable distance). For the remaining points, a linear decay is assumed, based on the increasing walk-time distances.

_Proximity rank weight_ : The indicator point closest to the sample will have rank 1, and subsequently farther points will have ranks 2, 3 and so on. Closeness rank weights are computed assuming a logistic decay based on the desired number of instances per indicator.  Eg. If 3 transit stops are requested by the user and if 5 are found within the service area, the closest 3 will have a higher weight followed by a steep drop in the weights of the other 2 transit stops. The desired weight for rank 4 is preset to 0.2.

_Area Indicators weight_ : This is calculated based on the presence of negative impact indicators (crime, crashes involving pedestrians) and positive impact indicators (historical monuments, street trees) in a service area, relative (percentage) to the city.

To peruse the mathematical model of this analysis approach, follow [this](https://github.com/esridc/walkability-analysis/wiki/Walkabilty-mathematical-model) link. 