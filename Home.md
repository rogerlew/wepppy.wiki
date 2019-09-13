# About

`wepppy` is an open-source Python package for running the Water Erosion Prediction Project (WEPP) model. WEPP is a physically based erosion model based on hydrology, plant science, and erosion mechanics. `wepppy` provides the functionality to support WEPPcloud, an online interface for running WEPP. This functionality includes:
* acquisition and processing of input datasets
* hillslope delineation using TOPAZ
* hillslope abstraction
* generation of climate files using CLIGEN
* acquitition and analysis of WEPP outputs
* implementation of additional models based on WEPP outputs (Ash, Debris Flow)


# The WEPP model

## Model Background

## Main Processes

# WEPPcloud Interfaces

WEPPcloud is an online interface that allows users to run WEPP, and other models, without explicit knowledge of GIS or even the area being modeled. WEPPcloud provides a set of interfaces and parameterization for a variety of modeling purposes.

## WEPPcloud US interface

This interface is for the continental US. As with all the US interfaces the hillslopes are delineated from the 2011 National Elevation Dataset (NED) 30m. The managements are based on USGS NLCD 2016. Soils are parameterized based on 
