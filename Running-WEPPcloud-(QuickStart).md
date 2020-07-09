# Running WEPPcloud (QuickStart)

The exact processing that takes place is dependent on the WEPPcloud interface being ran and the options that are selected. This document walks through running the US interface as a generic example.

## Web Browser

FireFox and Chrome are recommended for the most reliable experience. Microsoft Edge and Safari are also compatible. Internet Explorer is not recommended.

## User Accounts

WEPPcloud projects can be run anonymously. Anonymous runs are publically accessible and stored temporarily for up to 6 months. Users can create a free user account that will allow them to create private runs. By default runs are private and must be made public if users want them to be accessible by the URL. Users can also collaborate privately with other WEPPcloud users by adding members to the project.

### Account creation

To create an account click the "Register" button on the top of the homepage.

## Creating a Project
WEPPcloud projects are also referred to as runs, as in _model runs_. To start a project click on the "Start WEPPcloud Run" button.
![Start WEPPcloud Run](https://user-images.githubusercontent.com/3652906/68882533-30c82080-06c4-11ea-8274-9fd3dd7c03d0.png)

This creates a new project folder on the server.

### RunID and Interface Config

The newly created project has a unique RunID, underlined in red. This RunID is unique for every project and can be used to return to the project as well as for debugging purposes. In the cloud a project folder is created with this RunID.

A large array of functionality is provided by WEPPcloud through the use of interface configurations. Each interface has a configuration file ("config file") that can specify specific boundaries for the interface as well as specific datasets and processing for the interface. The config is specified after the RunID in the URL. In the image below it is underlined in blue. The "0" config is for the US (Most of the config names are more meaningful).

![RunID and Interface Config](https://user-images.githubusercontent.com/3652906/68883157-4ee25080-06c5-11ea-9b69-66f314c5a7ed.png)

# Selecting Map Extent

The first step is to specify the boundary for the catchment you wish to model. The extent of the map is used as the boundary for modeling. The map has controls to zoom in and out. It is also possible to double click on the map to zoom in. The map can be panned by clicking and dragging. The extent can also be specified by holding down shift will drawing a box. This is especially helpful when zoomed out.

The channel delineation is limited in the size of catchment areas that can be delineated. The limit is dependent on the TOPAZ processing parameters for Minimum Channel Length (MCL) and Critical Subcatchment Area (CSA). For this reason, it is suggested that you zoom into a level of 13 or greater. 

When setting the extent it is important that the ridgeline of the catchment you wish to model is within the boundary of the map. TOPAZ will fail if the catchment falls outside of the map when delineating subcatchments.

![Map](https://user-images.githubusercontent.com/3652906/68883858-b77dfd00-06c6-11ea-8630-1c34b6da480a.png)

# Channel Delineation

Once you are satisfied with your map extent the next step is to delineate the channel network by pressing the "Build Channels" button. In the cloud a DEM with a 30-meter resolution in UTM is acquired and ran through TOPAZ. The resulting channel map is then displayed on the map. The Channel Delineation Control provides the summary information regarding the map. These parameters can be used to create other projects with the exact same boundaries.

If the process fails the yellow box should be populated with error information. You may need to reset the map boundary or modify the MCL and/or CSA parameters to successfully delineate channels.

![Channel Delineation](https://user-images.githubusercontent.com/3652906/68884749-a7ffb380-06c8-11ea-8e26-1b0a0e7ea857.png)

The contents of the project folder can be viewed by clicking on the ⌘ icon to the top left. This launches the PowerUser Panel.
![PowerUser Panel](https://user-images.githubusercontent.com/3652906/68885514-2d379800-06ca-11ea-9a7d-890f898fb601.png)

If we select "/" under the Directory Views we can see the contents of the project directory.
[https://user-images.githubusercontent.com/3652906/68885688-7be53200-06ca-11ea-95bf-7c0d6b1e9150.png](Project Directory Browsing)

If we look in the dem folder we can see the raster "dem.tif" as well as a topaz folder.
[dem](https://user-images.githubusercontent.com/3652906/68885829-c49ceb00-06ca-11ea-8c30-278f79d4f646.png)

The topaz folder contains ASCII map outputs from TOPAZ as well as TOPAZ report files (.RPT) and input files (.INP). The .OUT files are binary files that are used by other TOPAZ executables.
![topaz folder](https://user-images.githubusercontent.com/3652906/68885939-f3b35c80-06ca-11ea-95bf-ac1d82339e41.png)

Any of these resources can be downloaded from the browsing interface. Or the entire project can be downloaded as a zip archive by clicking on the download button on the project's top menu bar.

# NoDb Model

WEPPcloud project runs are designed to be self-contained and to not rely on a centralized database. This is accomplished by storing model run information in JSON (JavaScript Object Notation) files. These are the .nodb files in the project's root folder. The .nodb files are serialized Python class instances that greatly simplifies modeling from a programmatic perspective. Even for non-programmers these files can be informative. Loading the topaz.nodb shows the following:
![topaz.nodb contents](https://user-images.githubusercontent.com/3652906/68886461-1b56f480-06cc-11ea-8291-d215764734c8.png)

# Setting the Outlet Location
The next step is to specify the outlet location. Clicking the "Use Cursor..." button will enable the outlet selection tool for the map. Selecting a drainage location on a channel will set the outlet point.  
![Setting Outlet](https://user-images.githubusercontent.com/3652906/68886637-6ec94280-06cc-11ea-94f3-5fca71269ba8.png)

After setting the outlet location a blue pin should appear on the map and the Outlet Control Component should list the outlet location.
![Map with outlet location set](https://user-images.githubusercontent.com/3652906/68886970-0169e180-06cd-11ea-92b6-7e5ca1efad3e.png)

![Outlet Control after setting location](https://user-images.githubusercontent.com/3652906/68887056-23fbfa80-06cd-11ea-8604-4d33ec9937a0.png)

# Subcatchment Delineation

The next step is to build the subcatchments. After building the map should depict the subcatchments. Subcatchment details can be viewed by selecting the magnifying glass tab on the pane to the right of the map. This enables the selection detail tool. Clicking on a subcatchment will populated the details panel.
![Map with subcatchments](https://user-images.githubusercontent.com/3652906/68887202-6e7d7700-06cd-11ea-92a7-6044eea0188e.png)

The Subcatchment Delineation Control Component should provide summary information about the watershed.
![Subcatchment summary](https://user-images.githubusercontent.com/3652906/68887461-e5b30b00-06cd-11ea-8047-894eadfd741e.png)

## TOPAZ Subcatchment and Channel Numbering

TOPAZ uses a unique numbering scheme where all the subcatchments end with "1," "2," or "3" and all the channels end with "4." Subcatchments to the right of a junction end with "2," and subcatchments to the left and with "3." Subcatchments that drain into a channel end with "1." Subcatchments and channels that are closer to the outlet have lower numbers.

## Hillslope Abstraction

TOPAZ produces raster maps that define the boundary of the catchment, the channels, the hillslope boundaries, and slope aspect and magnitude. These maps are used to parameterized abstracted hillslopes with length, width, and slope profiles based on the method described by Cochrane and Flanagan (2005). The procedure for abstracting hillslopes is implemented in Python and part of wepppy.

# Landuse

WEPP is capable of modeling a variety of landuse conditions and scenarios including agricultural rotations, bare land, rangelands, and forests under disturbed and undisturbed conditions. WEPPcloud has a database of WEPP managements, and uses the National Land Cover Database (NLCD) to assign managements to hillslopes. After building a summary table is provided for reviewing the managements within the catchment.

![Landuse Summary](https://user-images.githubusercontent.com/3652906/70350068-db8eb300-181a-11ea-8c96-3ec700c6ed84.png)

## Modifying landuse cover
The landuse covers are assigned from the management database. The cover values can be modified from the default values by clicking the gear icon. Below the selected landuse a dialog should appear to allow for setting groud cover, interill, and rill cover values. The values are saved when the selection is made.

![Modifying landuse cover](https://user-images.githubusercontent.com/3652906/70350832-66bc7880-181c-11ea-9c4c-48747164a57f.png)

The landuses can be viewed on the map by selecting the "Dominant Landcover" layer on the layer tab to the right of the map.
![Viewing Landuses](https://user-images.githubusercontent.com/3652906/70351880-bdc34d00-181e-11ea-98d6-0adadd9e153d.png)

# Soils

WEPPcloud builds WEPP soil files (7778 format) parameterized from the USDA's SSURGO/STATSGO database. After building a summary table is provided for reviewing the soils within the catchment. The soils file names are taken from the SSURGO/STATSGO MUKEYs.
![Soil Building](https://user-images.githubusercontent.com/3652906/70351636-3970ca00-181e-11ea-99af-70b06c790c54.png)

# Climate

WEPP uses CLIGEN climate files as input. CLIGEN is a climate generator capable of generating stochastic daily climates, single storm events, or observed climates from daily temperature minimum, maximum, and precipitation series. CLIGEN has a database of weather stations with monthly parameters. The first step in building a climate is to select a weather station as a basis for the climate files. The recommended method to select a climate station is to select the "Multi-Factor Ranking (Considers Distance, Elevation, and Climate)" radio button. Once selected, WEPPcloud evaluates 2400+ stations to find the best match based on distance, elevation, and monthly climate values from PRISM. After a few seconds the best match should appear in the selection dialog, and summary climate statistics should appear below the selected station.

![Climate Station Selection](https://user-images.githubusercontent.com/3652906/70352648-7342d000-1820-11ea-8650-4189042ec4bd.png)

The selection control lists the 10 best matching stations in descending order. After the station description in parenthesis is an ordinal ranking metric (lower is better) and the distance from the centroid of the catchment. The user can select any station in the list.

![Station Selection](https://user-images.githubusercontent.com/3652906/70352793-cc126880-1820-11ea-9f4a-dacdf452dc4e.png)

# WEPP

## Advanced Options

### Flowpath Processing

### Hourly Seepage

### Baseflow Processing

### Pollutant Processing

# References
Cochrane, T.A., Flanagan, D.C. (2005) Effect of DEM Resolutions in the Runoff and Soil Loss Predictions of the WEPP Watershed Model. Transactions of the ASAE, 48(1), pp. 109-120.