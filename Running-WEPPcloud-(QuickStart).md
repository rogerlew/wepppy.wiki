# Running WEPPcloud (QuickStart)

The exact processing that takes place is dependent on the WEPPcloud interface being ran and the options that are selected. This document walks through running the US interface as a generic example.

## Web Browser

FireFox and Chrome are recommended for the most reliable experience. Microsoft Edge and Safari are also compatible. Internet Explorer is not recommended.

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

