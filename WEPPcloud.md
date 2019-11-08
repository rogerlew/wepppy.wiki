# WEPPcloud

WEPPcloud is an online interface that allows users to run WEPP, and other models, without explicit knowledge of GIS or even the area being modeled. WEPPcloud provides a set of interfaces and parameterization for a variety of modeling purposes.


## Platform Architecture

WEPPcloud is a Python Flask web interface for running WEPP (and other hydrological) models in the cloud (remote servers). WEPPcloud uses the wepppy framework to acquire GIS data from a variety of sources. The framework automates the delineation of hillslopes by running Digital Elevation Models (DEMs) through TOPAZ. Climates can be stochastically generated or observed daily climate input files are created with the assistance of CLIGEN.

WEPPcloud allows anonymous users to create and store model runs. Users can also create accounts to access "PowerUser" features or to find and collaborate on model runs with other users. By default anonymous runs are always publicly available via the URL to the project. Any resources, such as  


## WEPPcloud US interface

This interface is for the continental US. As with all the US interfaces the hillslopes are delineated from the 2011 National Elevation Dataset (NED) 30m. The managements are based on USGS NLCD 2016. Soils are parameterized based on SSURGO where available and STASTGO where SSURGO is not available.