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

A large array of functionality is provided by WEPPcloud through the use of interface configurations. Each interface has a configuration file ("config file") that can specify specific boundaries for the interface as well as specific datasets and processing for the interface. The config is specified after the RunID in the url. In the image below it is underlined in blue.

![RunID and Interface Config](https://user-images.githubusercontent.com/3652906/68883157-4ee25080-06c5-11ea-9b69-66f314c5a7ed.png)

## Control Components

The web interface provides control components for the Map, Channel Delineation, Outlet Selection, Subcatchment Delineation, Landuse Options, Soil Options, Climate Options, and WEPP. 