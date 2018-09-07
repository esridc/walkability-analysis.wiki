
# **Summary of File Structure**

#### **Where are the files I've produced during my internship, and what do they contain?**

###### _Aaron Weinstock, ESRI R&D Arlington_
___
___
___

### **Summary**
___
The documentation below will detail the scripts/maps I've created during my ESRI internship and uploaded to ESRI Box/AaronWeinstock_Projects. Especially with regard to the walkability analysis, I'm hoping this will be helpful for accessing already cleaned input data and scripts for creating various analysis outputs.

The "On the Mac" and "On Windows Parallels" sections provide details on files and file structure. For a quick summary of what's really the most important, scroll to the bottom and check out the "Conclusion" section.



### **On the Mac: R Scripts, Python Scripts, Cleaned Data**
___
The only important thing for work going forward is the _Documents_ folder. This contains all the scripts written and all the data gathered for the walkability analysis. We'll walk through what's in each of the five subfolders in *Documents*.



#### **1. 00 R-ArcGIS Bridge Exploration**

**Summary** -- Contains the scripts, data, and output from the R-Bridge tutorials I wrote during my first few weeks. These are on github at ESRI/hub-tutorials, so these aren't hugely important.



#### **2. 01 Walkability Modeling**

**_R Scripts_ Subfolder**

**Summary** -- you probably don't need to look at files 1-14 unless you want to see the development process. **File 15** contains the most updated algorithm, and file 18 (the documentation for this algorithm) is published at **rpubs.com/aaronweinstock/walkabilityrasterV1**. A potential enhancement to this algorithm is available in **file 16**. **File 17** gives diagnostics for when a change to ESRI routing would be appropriate, and File 19 documents a potential model update that might manifest from such a change a change in routing methodology; it is published at **rpubs.com/aaronweinstock/walkabilityfutureupdate**. Finally, File 21 documents some potential model fixes and other more general enhancements, and is published at **github.com/esridc/walkability-analysis/wiki/Ideas-for-%22Going-Forward%22-with-Walkability**.
  
  1. **01 Original Concept for Walkability.Rmd** -- my original, overarching idea for the walkability analysis, most of which we've long since departed from. Not something you should ever need to look at, frame of analysis has changed quite a bit; but, it is published at rpubs.com/aaronweinstock/walkabilityoutline, and could be interesting to see the original concept
  
  2. **02 V1 Walkability Model Proposition.Rmd** -- original idea for the walkability score function. Involved a variable distance decay function, the use of area indicators to determine this function, and was unbounded in score. Not something you should ever need to look at, methodology has since been updated; but, it is published at rpubs.com/aaronweinstock/walkabilityestimation.
  
  3. **03 Solving for Steepness in Utility Decay.Rmd** -- defines how we solve for the steepness of logistic decay in the proximity rank weight function. This is still the method in use (specifically, we apply the Case 1 idea, and just pick the boundary weight ourselves). Could be useful because its still in use currently, but is published at rpubs.com/aaronweinstock/walkabilitysteepness, so you don't need to look at this file explicitly.
  
  4. **04 Different Forms for Dist and Utility Weights.R** -- explored how exponential and logistic decay curves looked for distance and proximity rank weight functions. Not something you should ever need to look at, these were just my personal tests.
  
  5. **05 V1 Functions to Calculate Walkability.R** -- original script for the functions needed to calculate walkability scores as defined by the model in file 2. Not something you should ever need to look at, model has since been updated and forms of these functions are in all workflow files.
  
  6. **06 V1 Walkability Test on DC.R** -- tests the functions in file 5 on the data from Washington DC. Uses the "Service Area Rings Method" (SA Rings) for obtaining routes: in ArcGIS, 10 1-minute rings were created around each sample point, and the distance from a sample point to a facilities indicator was defined by what ring it fell in. Not something you should ever need to look at, methodology has since been updated.
  
  7. **07 V1 Full Workflow.R** -- workflow functions for the original SA Rings algorithm: create a 1000 point regular sample over the city boundary, go to Arc to produce the service area rings, return to R to extract the distances to facilities indicators and apply the V1 model. Not something you should ever need to look at, methodology has since been updated.
  
  8. **08 V1 Full Workflow with Wrapping Function.R** -- same functions as file 7, but includes a function to wrap them all together so it can run at once. Not something you should ever need to look at, methodology has since been updated.
  
  9. **09 V2 Full Workflow - Fixed Sampling (See 12), Decay Params, Dist Decay.R** -- update to the model! applies an intelligent sample size calculation based on city size and number of streets (in WGS84 projection), a form of stratified regular sampling based on percent street coverage in neighborhod, an always-linear distance weight function, the addition of area indicators as additive terms to the score (based on percent occurring in a service area), and the introduction of bounded scores. Still uses SA Rings method for routing. Not something you should ever need to look at, methodology has since been updated.
  
  10. **10 V2 Walkability Model Proposition.Rmd** -- model definition for the model produced in file 9. Includes notes on updates made from the V1 model and why they were made. Not something you should ever need to look at, methodology has since been updated; but, it is published at rpubs.com/aaronweinstock/walkmodelupdate.
  
  11. **11 Stratified Regular Sampling Functions.R** -- functions that complete an intelligent sample size calculation based on city size and number of streets (in an equidistant projection), and form of stratified regular sampling based on percent street coverage in neighborhood. This is currently the sampling in use. Not something you should ever need to look at, these same functions are available in file 15 step 1.
  
  12. **12. Using Minkowski Distance to Approximate Routing.R** -- compared various levels of Minkowski distance (including euclidean and Manhattan distances) to a sample of routes created using "Connect Origins to Destinations" in ArcGIS online. Concluded that Manhattan distance was best of these. Not something you should ever need to look at, this method did not wind up being used.
  
  13. **13. Comparing Manhattan Distance to SA Rings and OD Cost.R** -- for the city of Manhattan, compared walk times produced by Manhattan distance to those estimated by SA Rings and those computed by OD Cost Matrix. Found out Manhattan distance wasn't that great, and prone to failing miserably in some situations. Not something you should ever need to look at, this method did not wind up being used.
  
  14. **14 Graph Method to Approximate Routing.R** -- functions to approximate a street network by creating a graph from a streets shapefile, and perform routing by approximating points to vertices and using a shortest path algorithm along the graph. This is currently the methodology in use. Not something you should ever need to look at, these same functions are available in file 15 step 3.
  
  15. **15 V3 Full Workflow - Fixed Sampling, Routing.R** -- this is the workflow as it stands right now: includes updated equidistant projection sampling, and routing along an approximated graph. **This is the most important file created, as it contains the most updated form of all functions, and the most updated form of the process algorithm.** This will DEFINITELY need to be accessed.
  
  16. **16 Potential Update to Distance Decay from NHTS.R** -- functions to estimate a distance weight function based on data from the National Household Travel Survey: for a particular city, produces the empirical cdf of all walking trips to a each individual indicator (so 4 ecdfs), and takes 1 - ecdf(route_minutes) as the weight assigned to that walk-time distance. Could be an interesting enhancement, because right now our distance weight function is more or less a heuristic that we think is logic. Check it out if you think it's a good idea.
  
  17. **17 Exploring Use of ODCM.R** -- functions that, from a list of walk-time distances produced using the graph approximation, estimate the credit usage of various routing methodologies employing ESRI network tools. Could be useful if we ever want to move to ESRI tools for routing (which would be ideal, because it's better)
  
  18. **18 V3 Walkability Model Proposition.Rmd** -- documents the algorithm applied in file 15, including model specifications and description of all steps in the process to create a walkability raster. **This is the second most important file created, as it contains a detailed description of what the algorithm does and how it works.** Published at rpubs.com/aaronweinstock/walkabilityrasterV1, so you don't need to look at this file explicitly. Note that this "V3" is referred to as "V1.0" online; because this is the first 'published' version, I'm referring to it as the 1.0 Version, even though it's technically the 3rd attempt.
  
  19. **19 Potential Update to Score Function for Minimized Routing.Rmd** -- documents a potential revision of the walkability score model (i.e., step 5 in file 15) that allows for routing to fewer indicators. Could be interesting if we ever want to move to ESRI tools for routing, beacuse we'd want to route to fewer facilities indicators to save credits. Also just useful to consider walkability from a fresh perspective. Published at rpubs.com/aaronweinstock/walkabilityfutureupdate, so you don't need to look at this file explicitly.
  
  20. **20 Dealing with Area Indicators without SA.R** -- testing if using buffers instead of services areas as the intersecting feature for area indicators is appropriate. It does! Probably not something you should ever need to look at, we know it will work okay. Can reference if we want to do further testing.

  21. **21 Summary of Enhancements.Rmd** -- documentation of 3 potential enhancements to the walkability algorithm: buffers instead of service areas, using national-scale open data, and finding replacements for historic sites/street trees as area indicators. Published at github.com/esridc/walkability-analysis/wiki/Ideas-for-%22Going-Forward%22-with-Walkability, so you don't need to look at this file explicitly.
  
**_Python Scripting_ Subfolder**

**Summary** -- This is a PyCharm project with Python versions of the walkability algorithm (both raster and vector) that run mostly on the API. These are ALL things you should take a look at! Will be really useful once we put this in ArcPy because we can copy a lot of the code!

  1. **ArcGIS API for Raster.py** -- using the ArcGIS API, this produces service areas for an existing sample, routes using OD Cost Matrix, calculates walkability score, produces a vector of walkability scores for the sample, and writes a walk score-enriched sample points shapefile to my ArcGIS online account (this can be configured pretty easily). RUNS REALLY SLOW... took 2 hours 15 minutes for 101 points in Manhattan. Useful for getting walkscores over a small subset of points though.
  
  2. **ArcGIS API for Summary Stats from Raster.py** -- Using the ArcGIS API, this will geocode a given address, find its neighborhood, and returns the gives point score (by closest sample point in neighborhood), neighborhood median, and city median. Meant to approximate the raster querying function we ultimately want in place. This is the Python equivalent of the "Obtaining Summary Stats" function in R script file 15. Like that function, this is an APPROXIMATION of the process we'll actually use, so this does NOT define the actual methodology.
  
  3. **ArcGIS API for Vector.py** -- using the ArcGIS API, this geocodes an address, produces a service area, routes using OD Cost Matrix, calculates walkability score, and produces a walkability score along with a web map featuring the service area and points for all walkable indicators. The web map is currently set to publish to my ArcGIS online account, but this can be configured pretty easily
  
  4. **Potential ArcPy Code for Raster.py** -- I only got ArcPy up and running on my computer towards the end of my time at ESRI (and it was a hacky method to get it going in a Jupyter notebook), but during UC week I cooked up this script that I *think* will work in ArcPy for raster creation. With the exception of sample generation (it includes sample size determination, just not actual sampling, as I think we might only be able to do this in R), this is a collection of functions that would represent a complete top-to-bottom algorithm, and could ultimately be edited to represent the tool used to create the raster. Again, though, I'm not sure what works and what doesn't because I never got the chance to test it in ArcPy.

**_Example Walk R-Bridge Tools_ Subfolder**

**Summary** -- a couple functions exemplifying how some of the walkability analysis function could be written as geoprocessing tools using the R-Bridge. For both functions, however, the methodologies applied are no longer in use, so these functions are really just examples!

  1. **Minute Extract from SA Rings Tool.R** -- under the SA Rings method, obtain walk-time distances to walkable facilities indicators. Never tested in ArcGIS, so may need to be edited a tad to ensure functionality
  
  2. **Regular Sampling Tool.R** -- under the non-stratified regular sampling method, produces a sample shapefile for the walkability analysis for a city. Tested in Arc and definitely works, but note that this form of sampling is no longer in use! A similar tool that applies the stratification in use now will need to be used in this analysis, because ArcGIS doesn't support spatial regular sampling.

**_Walkability Shiny App Attempt_ Subfolder**

**Summary** -- During UC week, I tried to build a shiny app that would demonstrate what I wanted the user interface to look like. The only file in this folder is the app itself. Not something you should ever need to look at, it is incomplete because I stopped working on it to focus on tuning the model, but could be a good reference.



#### **3. 01 Walkability**

**_CHI_, _DC_, _LA_, _NYC_, _DEN_, and _PDX_ Subfolders**

**Summary** -- THIS IS WHERE THE TEST DATA LIVES! Each of these subfolders contains the walkability input data for that city. Within these folders, the subfolders that contain still-relevant data are **_City General_, _Decay Parameter Input_, and _DUC Input_**; the *!Sample* and *DUC_Intersects* folders are kept around in case we ever want to reference some old methodology. The R Scripts operate based off of the consistent file structure/folder naming used in these folders, so if you plan to use the R Scripts with new data, follow this structure unless you want to change all read-write statements!

All folders follow the same interior structure, so I'll just walk through what that structure is generally.

  1. ***!Sample* Subfolder** -- contains four consistently named files relating to the sample for the city. **With the current structure of the model, you do not need anything in this folder! These are all dervied from the old sampling method and V2 walkability model**
  
    1. "Systematic_Sample.shp" -- the original 1000 point regular sample (i.e., the sample by the old method)
    
    2. "Sample_Service_Areas.shp" -- the service areas for the above points, with 10 service areas per point (i.e., the service area rings)
    
    3. "Walk_Enriched_Sample_(city).shp" -- the sample with walkability scores (by the V2 model) added as an attribute
    
  2. ***City General* Subfolder** -- contains 3 subfolders, each with 1 shapefile
  
    1. *City_Boundary* subfolder -- contains a shapefile with the outline of the city
    
    2. *City_Streets* subfolder -- contains a shapefile with the streets of the city
    
    3. *Neighborhoods* subfolder -- contains a shapefile with the neighborhood boundaries of the city
    
  3. ***Decay Parameter Input* Subfolder** -- contains 4 subfolders, each with 1 area indicator shapefile
  
    1. *Crashes* subfolder -- contains a shapefile with the pedestrian-related crashes in the city
    
    2. *Crime* subfolder -- contains a shapefile with the incidences of crime in the city
    
    3. *Historic Sites* subfolder -- contains a shapefile with the locations of National Registry of Historical Places in the city (derived from the NHRP Points national dataset, by selecting by attribute for the city name)
    
    4. *Street Trees* subfolder -- contains a shapefile with the locations of street trees in the city
    
  4. ***DUC_Intersects* Subfolder** -- contains four consistently named files representing the intersections of facilities indicators with the service area rings. **With the current structure of the model, you do not need anything in this folder! These are all created for use with the SA Rings method**
  
    1. "SA_Grocery.shp" -- intersection of service areas with grocery stores
    
    1. "SA_Health.shp" -- intersection of service areas with health centers

    1. "SA_Schools.shp" -- intersection of service areas with schools
    
    1. "SA_Transit.shp" -- intersection of service areas with transit stops
    
  5. ***DUC Input* Subfolder** -- contains four subfolders, each with 1 facilities indicator shapefile
  
    1. *Grocery* subfolder -- contains a shapefile with grocery store locations in the city
    
    2. *Health* subfolder -- contains a shapefile with health center/hospitcal locations in the city
    
    3. *Schools* subfolder -- contains a shapefile with school locations in the city
    
    4. *Transit* subfolder -- contains a shapefile with subway stop locations in the city


**_NHTS Data_ Subfolder**

**Summary** -- Contains the data (in CSV format) from the National Household Travel Survey used to create the distance weighting function option presented in R script file 16. All the data is in the _Ascii_ subfolder, and the useful data for the proposed function is in "DAYV2PUB.csv". You'll never need to access this data directly, though, because it is automatically referenced in the functions.

**_To Upload to ArcGIS Online_ Subfolder**

**Summary** -- folders in this subfolder contain the walkability analysis input data in .zip format, so they can be easily uploaded to online

  1. ***Chicago*, *Washington DC*, *Los Angeles*, and *Manhattan* Subfolders** -- contain .zip folders of all facilities indicators and area indicators shapefiles needed for walkability analysis. Also includes a .zip folders for the original 1000 point regular sample. These have already been uploaded to my ArcGIS online to use in the ArcGIS API Python scripts, but others may want them!

  2. **_All Samples + Indicators_ Subfolder** -- includes .zip folders for the original 1000 point regular samples -- called "Points(City).zip" -- and all facilities indicators bound together into one shapefile -- called "Indicators(City).zip". This will be useful for sampling studies of new methods, as well as using ESRI routing tools and making fewer calls to those tools. These have already been uploaded to my ArcGIS online account, but others may want them!
  
**"Walkability_Static_Rasters_From_SA_Rings.pdf"**

**Summary** -- An ArcGIS Pro .pdf layout of the static walkability rasters for Chicago, DC, LA, and Manhattan created using the V2 model (methodology no longer in use). Could create a new .pdf just like this using the V3 (most updated) algorithm using the rasters in ArcGIS Pro project 5. Probably don't need/want to reference any more, since we've since updated the model; but, the pattern is still similar, so this would do in a pinch!



#### **4. Walk_Final**

**Summary** -- This folder contains **the sample, service areas, and walk score-enriched sample for each of the four test cities using the most updated algorithm (V3)** So, this reflects the current walk score function specifications and current intelligent sample size generation/stratified regular sampling processes. Each city has 3 files associated with it, and the files follow the following naming structure:

  1. "(City)_Stratified_Regular.shp" -- point shapefile of the stratified regular sample with intelligent sample size for the city
  
  2. "(City)_Service_Areas.shp" -- polygons shapefile one 10 minute service area for each point in the stratified regular sample
  
  3. "(City)_Walk_Enriched.shp" -- point shapefile of the stratified regular sample with an attribute for walkability score at that point
  
All similar outputs for new data should be saved here, and follow the same naming structure! The V3 algorithm as written in R (R script file 15) relies on this being true.



#### **5. Walk_Inputs**

**Summary** -- This folder contains the .Rdata files for the V3 algorithm-created list of walk-time distances, data frame of area indicator percents, and vector of sample walkability scores. They are saved here so that, so long as the algorithm isn't changed, you don't have to keep reproducing these results! Each city has 3 files associated with it, and the files follow the following naming structure:

  1. "(city)_minutes.Rdata" -- list of walk-time distances from each sample point to all walkable indicators for a city
  
  2. "(city)_swing.Rdata" -- data frame of percent of area indicators in each sample point's service area
  
  3. "(city)_walkscores.Rdata" -- vector of walkscores for each sample point
  
No other scripts rely on this data, so the organizational structure here isn't crucial; however, it is probably best to save all such outputs with new data to this folder with the same naming structure for consistency.



### **On Windows Parallels: ArcGIS Pro Projects**
___
The only important thing for work going forward is the [ArcGIS Pro] _Projects_ folder. This contains all the ArcGIS Pro projects created for and containing information about the walkability analysis. Specifically, each subfolder in *Projects* is an ArcGIS Pro project. We'll walk through what's contained in this folder.



#### **1. Projects**

**Summary** -- you probably don't need to look at projects 1-4 unless you want to see the development process. **Project 5** contains the most updated rasters from the analysis. Project 6 contains a test using ESRI routing tools, which we learned will work but will be very expensive.

  1. **01 SA Rings Rasters 1** -- rasters for the four test cities created using the V1 model specifications. The geodatabase contains four rasters, named "(city)_IDW", that were created using IDW with search radius 4 points and distance power 2. Not something you should ever need to look at, methodology has since been updated.
  
  2. **02 SA Rings Rasters 2** -- rasters for the four test cities created using the V2 model specifications. The geodatabase contains 8 rasters. Four are named "IDW_pow2_sear4_(city)", and were created using IDW with search radius 4 points and distance power 2. Four are named "(city)_CityRaster", and were created using Extract by Mask on the IDW rasters using the city boundaries. These were the rasters used to create the .pdf layout saved in *Mac/Documents/01 Walkability Modeling*. Not something you should ever need to look at, methodology has since been updated.
  
  3. **03 Simple vs Intelligent Sampling** -- rasters for DC comparing the original 1000 point regular sampling vs the intelligent sampling methodology currently in place. The geodatabase contains 2 rasters: "By_Regular1000Pt" is the IDW raster for the original sampling, and "By_FishnetPtsNearStreets" is the IDW raster for the intelligent sampling. Not something you should ever need to look at, we've already decided intelligent sampling is better.
  
  4. **04 Graph vs SA Rings** -- rasters for LA and NYC comparing the SA Rings method to the Graph Approximation method for routing. The geodatabase contains 4 rasters: those named "(city)_Ring_Raster" are the IDW rasters using routing by the SA Rings method, and those named "(city)_Graph_Raster" are the IDW rasters created using routing by the Graph Approximation. Not something you should ever need to look at, we've already decided the Graph Approximation is preferred.
  
  5. **05 Graph Rasters 1** -- rasters for the four test cities created using the V3 model specifications. **This is the most important project created, as it contains the most updated form of all static rasters.** The geodatabase contains 15 files. Five are rasters following the naming structure "(city)_IDW24", and are the IDW search=2 power=4 rasters for each city. Five are rasters following the naming structure "(city)_Extract", and are the Extract by Mask rasters by the city boundaries. Five are point shapefiles following the naming structure "(city)_WalkRasterPoints", and are the raster-to-point files for each city's extraction. The map also contains the Walk Enriched Sample shapefiles for each city for reference. Should be accessed to observe the most current rasters!
  
  6. **06 ESRI Routing** -- feature sets containing the output of Generate Origin-Destination Cost Matrix (ODCM) with a search cutoff of 10 minutes. This goes along with the idea of running ODCM once over all indicators and all sample points, but limiting the output to those routes under the maximum specified maximum walk-time distance (which here is 10 minutes). Note that this approach will almost always be too credit intensive, but I wanted to see how it'd work, and it looks like it'd work really well (and cut a lot of time) if ever possible, because then we'd only have to make one call to a network tool, and we could extract our routes for each point and facilities indicator by filtering the attribute table by IDs. The geodatabase contains 3 shapefiles: "feature_set" (Output Routes ODCM on the map) contains the route details, "feature_set1" (Output Origins ODCM on the map) contains the sample point (origin) details, and "feature_set5" (Output Destinations ODCM on the map) contains the destination (indicator) details. The map also contains all the DC's facilities indicators, as well as DC's walk enriched sample and service areas for reference. Not something you should ever need to look at, we know this would work it's just really expensive!



### **Conclusion**
___
These are the absolutely must-have files, and why:

**Documents/01 Walkability Modeling:** Six R files and a Python Project

  1. **R Scripts/15 V3 Full Workflow - Fixed Sampling, Routing.R** -- most updated walkability analysis algorithm
  
  2. **R Scripts/16 Potential Update to Distance Decay from NHTS.R** -- potential analysis enhancement of distance weighting function based off National Household Travel Survey
  
  3. **R Scripts/17 Exploring Use of ODCM.R** -- functions to estimate cost of various routing methodologies involving ESRI network tools
  
  4. **R Scripts/18 V3 Walkability Model Proposition.Rmd** -- file 15 algorithm documentation, published at rpubs.com/aaronweinstock/walkabilityrasterV1
  
  5. **R Scripts/19 Potential Update to Score Function for Minimized Routing.Rmd** -- documentation of potential model revision if we move to routing with ESRI tools, published at rpubs.com/aaronweinstock/walkabilityfutureupdate
  
  6. **R Scripts/21 Summary of Enhancements.Rmd** -- documentation for potential model fixes, published at github.com/esridc/walkability-analysis/wiki/Ideas-for-%22Going-Forward%22-with-Walkability
  
  7. **Python Scripting** -- python versions of the walkability algorithm using the ArcGIS API; also includes a test script in ArcPy
  
**Documents/01 Walkability (Whole Folder):** Data for each of the five test cities -- DC, Chicago, LA, NYC (Manhattan), Denver, and Portland

**Documents/Walk_Final (Whole Folder):** Stratified regular sample, service areas, and walk score enriched sample for each of the four test cities, produced using the most current algorithm

**Documents/Walk_Inputs (Whole Folder):** List of route minutes, table of percent nearby area indicators, and vector of walk scores for each of the four test cities, produced using the most current algorithm

**Projects/05 Graph Rasters 1:** ArcGIS Pro project containing rasters for each of the four test cities produced using the most current algorithm


