# **Ideas for "Going Forward" with Walkability Analysis**

#### **Thoughts on and potential enhancements for the V1.0 walkability raster creation algorithm**

###### _Aaron Weinstock, ESRI R&D Arlington_
___
___
___
### **1. Replace service areas with buffers as the intersecting feature in the algorithm**
___
As it stands right now, service areas serve two roles in the walkability analysis:

  1. Intersecting feature for walkable instances of facilities indicators from a sample point. Because the current routing algorithm isn't exact (i.e., doesn't use a well-defined street network), using service areas is crucial to define the proper extent of a walkable area and ensure no non-walkable points may become considered walkable due to routing inaccuracies.
  
  2. Area over which to aggregate the occurrence of area indicators.
  
However, at a cost of 0.5 credits per polygon, the use of service areas is very cost intensive, especially in large cities or areas. One solution is to use a simple buffer (with radius = 5/6 km -- the maximum distance a person could walk in 10 minutes at 5 km/hr) to replace service areas. Below are the benefits, with regard to each of the uses above:

  1. Eliminating service areas would allow us to use ESRI routing tools, as the primary reason that routing is currently done via approximation is cost constraints. The primary benefit is that our routing accuracy would increase by using ESRI tools! Moreover, in this case, it would not matter that a buffer might catch more instances of a facilities indicator than are actually walkable, because ESRI tools would allow us to specify a time cutoff at which to stop searching for points. The only downside would be potential sunk credit cost if we choose to use OD Cost Matrix to perform routing (however, this would likely be very, very low, due to the 0.0005 credit/point pair cost of using OD Cost Matrix).
  
  2. A buffer may actually provide a more reasonable estimate of the "immediate area" around a point than a service area. For example, imagine a sample point is located on a state route, whose traffic volume and size will result in a small walking service area that likely includes only area along that state route. If no crimes are occurring along that state route (and consequently, no crimes are occuring in that service area), but are occurring quite frequently on streets a block or two removed from that state route, would we still not consider the area around that sample point a "high crime area"? With service areas, we run the risk of being too restrictive with regard to the immediate area around a point. This could result in improperly defined amounts of area indicators proximate to a point, relative to what we'd normally consider to be a proximate area.
\


### **2. Make use of more national-scale open datasets**
___
Right now, we imagine that we'll require each city to provide all necessary indicators for this analysis: neighborhoods, streets, grocery stores, health centers, schools, transit stops, crime, crashes involving pedestrians, NHRP historic sites, and street trees. This is a lot of data, and it could be the case that some cities don't compile all of these datasets! Though it is ultimately the responsibility of each city to collect and maintain the proper data, we don't want to make a tool that cities cannot use. One way to help alleviate this problem is to make use of some pre-existing national-scale datasets for indicators, and use the extent of a city's boundaries as a clipping feature by which to define the city's indicators.

Already on https://hub.arcgis.com/pages/open-data, a number of datasets are available that could be used in this manner:

  1. All US non-collegiate public schools: https://hub.arcgis.com/datasets/EPA::public-schools-us-2015-nces
  
  2. All US "health centers", including hospitals, medical centers, federally qualified health centers, home health services, and nursing homes: https://hub.arcgis.com/datasets/geoplatform::u.s.-healthcare-sites
  
  3. All US public transit rail stops: https://hub.arcgis.com/datasets/8bbbdb517f524094952bafc939998239_0
  
  4. All US public transit stops, by the National Transit Map: https://hub.arcgis.com/datasets/usdot::ntm-srbb-stops
  
Other documents published at https://hub.arcgis.com/pages/open-data make use of US supermarket point data, which means that grocery store data should also be available through ESRI [though I cannot seem to find/access it currently]

Furthermore, outside of ESRI, the National Park Service publishes a point shapefile of all National Registry of Historical Places (NHRP) sites at https://mapservices.nps.gov/arcgis/rest/services/cultural_resources/nrhp_locations/MapServer/0 (this is the file by which we currently define historical sites!)

If we make use of these and/or other national-scale open datasets, we could significantly limit the amount of indicators that we request from cities, and potentially open up this analysis to cities that otherwise may not be able to participate in it! (For example: New Orleans doesn't maintain publicly available transit stop data, but we could obtain this by clipping the rail stops file from Hub). Alternatively, these types of files could serve as a "back-up" option for a city who doesn't have a set of a particular facilities indicator at the ready.
\


### **3. Replace "historic sites" and "street trees" with other more relevant or common area indicators**
___
Currently, historic sites (mainfest in NHRP sites) and street trees are used to model the "aesthetic" or "pleasure in walking" qualities of an area. These were picked due to perceived relatedness and availability, but it is true that any number of elements could be selected to model walking quality in an area. Furthermore, with regard to street trees specifically, we've found that the data isn't as common as we previously thought; many cities do not maintain this type of data! Consequently, we may consider some different area indicators to model the qualities of an area that contribute positively to its walkability.

Listed below are a few area indicators that might be considered in place of/in addition to historic sites and street trees:

  1. Parks -- either as simple points, or percent of street length through parks [polygons] relative to total street length through parks in the city
  
  2. Sidewalks -- would probably be most accurately represented as percent of streets in a service area/buffer with streets. Because this would not be relative to a city total, we would have to rethink how to enter it into the model (Potentially as a scalar term to score? The logic for this would be that even though we're routing along streets out of necessity, in theory you're probably not walking unless there's a sidewalk)
  
  3. Tree canopy coverage -- from NCLD data, take the difference between the average percent canopy coverage in a service area/buffer and average percent canopy coverage in a city. Could use a similar procedure that only considers canopy coverage over street areas as well. Or, could use area with canopy coverage greater than some cutoff in the service area/buffer relative to the total area in the city with that at least that much canopy coverage
  
  4. Air quality -- ideally, this would use live-time data, but could work in a similar way to the last idea posed above: area in the service area/buffer with "great" air quality relative to total area in the city with "great" air quality.
  
Note that these are just a few ideas; there are certainly more ways to consider the above listed elements, in addition to a greater range of elements in general that positively affect walking quality in an area! The goal in moving away from historic sites/street trees would simply be to achieve data that are more practically relevant to walkability, and that have a higher likelihood of being maintained by a city (that said, I personally think street trees is a really great thing to include, and should be kept around if possible!)
  

  