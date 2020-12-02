# WEPPcloud

The Water Erosion Prediction Project (WEPP) model is a hydrology and erosion model wildly used by academics and land managers to assess the effects of land management changes on runoff and sediment yield. Even for advanced users, data preparation is a lengthy process that involves downloading various maps and datasets, and processing and saving the data in formats that are readable by the model. 
[WEPPcloud](https://wepp1.nkn.uidaho.edu/weppcloud) is an online interface for the WEPP model that facilitates input data preparation and hydrologic simulations from any computer connected to the internet. The user can zoom in to a location, identify an area of interest, and delineate a watershed. Then based on a series of options that involve selection of soils, managements, and weather information from national or locally-stored databases, the user can quickly get estimates of runoff and soil erosion for their watershed of interest. Results are displayed in the web browser as text files and as geospatial maps and are also downloadable. Most hydrologic simulations can be completed within a few minutes, depending on the size of the watershed. 

## Related Work

### Windows WEPP

Several WEPP interfaces are available for different applications. The USDA Agricultural Research Service National Soil Erosion Research Lab (NSERL) is the agency the manages the model development and handles all the updates and releases (Laflen et al., 1991; Flanagan and Nearing, 1995). The WEPP Windows interface can be ran on personal computers for individual hillslopes or small agricultural catchments. For a complete list of model documentation, updates, and other information related to the WEPP model see:
[https://www.ars.usda.gov/midwest-area/west-lafayette-in/national-soil-erosion-research/docs/wepp/](https://www.ars.usda.gov/midwest-area/west-lafayette-in/national-soil-erosion-research/docs/wepp/)

### NSERL WEPP Online

NSERL is also the developer of an online interface for the WEPP model (Frankenberger et al., 2011), which allows the WEPP model to be set up for small watersheds and ran using a web browser: 
[https://milford.nserl.purdue.edu/ol/wepp/verify.php](https://milford.nserl.purdue.edu/ol/wepp/verify.php)

Additionally, researchers at NSERL are working on developing other online interfaces at both hillslope and watershed scales for land managers interested in evaluating the effects of runoff and erosion from various agricultural practices. 

### GeoWEPP

An ArcGIS version of the model (GeoWEPP, Renschler, C.S., 2003) has been developed for users that are familiar with GIS:
[http://geowepp.geog.buffalo.edu](http://geowepp.geog.buffalo.edu)

GeoWEPP guides users through a series of questions that facilitate data preparation and model runs. The model is ArcMap dependent and a user needs to update GeoWEPP with every ArcMap update. 

### WEPPcloud

Was mainly developed for forestry applications as a joint effort between University of Idaho and Forest Service Rocky Mountain Research Station, however, various parts of the interface were developed in collaboration with USDA ARS, Swansea University, and Michigan Technological University.

## Platform Architecture

WEPPcloud is a Python Flask web interface for running WEPP (and other hydrological) models in the cloud (remote servers). WEPPcloud uses the `wepppy` library to acquire and process GIS data from a variety of sources. `wepppy` contains a scientific Python-based hillslope abstraction routine and functionality for running WEPP at the watershed scale. This eliminates the need for TopWEPP (a.k.a. TopWEPP2, prepwepp) and improves the flexibility and reliability of the process. WEPPcloud automates the delineation of hillslopes by running Digital Elevation Models (DEMs) through TOPAZ. The climates can be stochastically generated or observed daily climate input files are created with the assistance of CLIGEN. Additional climate processing functionality is available (dependent on the region) to spatialize climates on monthly gridded daily temperature minimums, maximums, and precipitations. In the US there is support for generating daily observed (historical) climate files from DAYMET or GRIDMET.

![Platform Architecture](https://user-images.githubusercontent.com/3652906/87733873-d9fc7480-c785-11ea-8a03-3c64d0a3ec18.png)

## User Accounts

WEPPcloud allows anonymous users to create and store model runs. Users can also create accounts to access "PowerUser" features or to find and collaborate on model runs with other users. By default, anonymous runs are always publicly available via the URL to the project. Be aware, that any resources, such as soil burn severity maps, that are uploaded to the interface would be publically available. If logged in the created runs are private by default and are only available to the project owner and collaborators. Private runs can be made publically available if collaborators wish to share them. It is suggested that the runs also be made "Read Only" to avoid having viewers accidentally alter the model results.

## WEPPcloud interfaces

WEPPcould can be used for a variety of purposes from agricultural and Pre- and Post-fire forest/rangeland erosion prediction. To accommodate the range of potential applications multiple WEPPcloud interfaces have been developed for several different regions and applications.

### US (United States)

This interface is for the continental United States. 

### US PEP (Post-Fire Erosion Prediction)

This interface is for the continental United States. Soils and landuses are parameterized based on soil severity burn maps uploaded by the user.

### US PEP-RRED (Post-Fire Erosion Prediction - Rapid Response Erosion Database)

This interface is for the continental United States. Soils and landuses are parameterized based on soil severity burn maps uploaded by the user. The soils are obtained from the RRED.

### LT (Lake Tahoe)

This interface is for the Lake Tahoe Basin. The interface utilizes phosphorus soil samples to estimate P loading. The channel erosion parameters have been calibrated for the western shore.

### LT-Fire (Lake Tahoe)

This interface is for the Lake Tahoe Basin. Soil Burn Severity is estimated from a random forest classification model developed specifically for Lake Tahoe. This interface also incorporates phosphorus soil data.

### Portland

This interface is for the Portland Municipal Watershed. SSURGO is not available for the entire watershed, so this interface parameterizes soils based on a soil survey conducted by Portland.

### US RHEM (Rangeland Hydrology Erosion Modeling)

This interface provides a watershed scale online interface for RHEM. It parameterizes soils based on cover values obtained from the NLCD 2016 Shrubland database.

### EU (Europe)

This interface is for Europe.

### EU-PEP (Europe Post-Fire Erosion Prediction.

This interface is for Europe. Soils and landuses are parameterized based on soil severity burn maps uploaded by the user.
