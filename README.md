# PG&E Distribution Grid Analysis - GDA Final Project
This workspace holds files for the final project completed for ENVIRON859 Geospatial Data Analytics at Duke University.

Completed by Sarah Hall\
sarah.j.hall@duke.edu\
Fall 2026

# PG&E Distribution Grid Analysis 
This project explores PG&E distirbution grid data provided through the Grid Resource Integration Portal.

The original goal was to create a network model of San Jose's distribution grid, which could be used in a future workflow exploring power outages and critical service access. Unfortunately, I ran into major connectivity issues when building the network model, so I pivoted due to time constraints. I still include the network notebook in this workspace. It has an overview of the challenges I faced and the troubleshooting steps I initially tried. It also provides a basis for completing a network model in the future with more troubleshooting. 

My finished product is a complete geoprocessing workflow (`PGE_Distribution_Grid_Workflow.ipynb`) that can be used to download distribution data from PG&E for a specific Division in California, create a complete distribution grid dataset with cleaned missing voltages, and produces summary figures and maps. This tool makes it easier for users to access PG&E data, and to create a more complete dataset ready for future analysis. The resulting figures and interactive plots allow for a visualization of the completeness of the distribution grid data, and for users to quickly characterize the distribution infrastructure (where does infrastructure exist, how is it connected, what are the line voltages). Distribution grid data can be used in many different ways. This data could be connected with data on natural hazard exposures to quantify exposure, or connected to critical service access metrics to quantify what the relative importance of infrastructure to the community. Another future task could be to compile and compare summary statistics on all PG&E divisions. This would require tweaking my final workflow to run through each division and capture results into a dataframe. The data cleaning process was also designed around the San Jose Division, so there are other improvements that could be incorporated to improve cleaning success rates for other Districts.  

# Workspace Structure

- `Data/Raw` : Original source datasets are exported here (note these are not pushed to github due to size limitations)
- `Data/Processed` : Cleaned datasets used for analysis are exported here
- `Scripts/` : Jupyter notebooks for data import, cleaning, and exploration 
    - `San_Jose`: Folder contains the data import and data exploration scripts used as v1 for the final geoprocessing workflow. Text commentary is specific to the San Jose dataset.
    - `PGE_Distribution_Grid_Workflow.ipynb`: Notebook with full geoprocessing workflow (final product)
    - `Network_Building_Exploration.ipynb`: Notebook with network building attempts, note that this is not a complete product

# Dataset Overview 

## Input Data
The cleaned dataset was created from PG&E's GRIP data accessed through ArcGIS REST Endpoints. GRIP provides distribution and transmission grid data, including attributes such as voltage, hosting capacity, load forecasts, and DER forecasts. 

GRIP User Guide: https://www.pge.com/assets/pge/docs/about/doing-business-with-pge/pge-grip-user-guide.pdf

The specific datasets used for this project are:
- Distribution Planning Region (DRP) : [ArcGIS REST Link](https://services2.arcgis.com/mJaJSax0KPHoCNB6/ArcGIS/rest/services/DRPComplianceRelProd/FeatureServer)
    - Distribution Substations 
    - Feeder Detail 
    - Line Detail 
- Limited Generation Profile (LGP): [ArcGIS REST Link](https://services2.arcgis.com/mJaJSax0KPHoCNB6/ArcGIS/rest/services/LGP_API/FeatureServer)
    - Line Detail

## Cleaned Dataset

Two cleaned datasets are already in the processed data folder. Running the workflow for other Divisions will add new geopackages to the folder as well. 

The cleaned distribution dataset for San Jose is stored: `Data/Processed/San_Jose_Distribution_Clean_Voltage.gpkg` 
The cleaned distribution dataset for Central Coast is stored: `Data\Processed\Central_Coast_Distribution_Clean_Voltage.gpkg` 

Workflow:
* Compile full distribution line dataset:
    * The base line data is from the DRP line dataset, and any missing feeders are filled in with the LGP data. The DRP feeder level dataset is used as a reference for the total number and specific set of feeders. 
* Clean voltage data
    * missing voltage data is filled in either using lines grouped by substation ID and feeder prefix or matching lines to substations using the substationID

All cleaned datasets created through the workflow notebook will be saved here unless otherwise altered. Data dictionary applies across Divisions. 

Each row represents a distribution line section (a distribution feeder is made of of many line sections). 

| Variable Name | Description | Units
|---|---|---|
| FeederId | Unique feeder ID (5-digit substation ID + 4 digit feeder ID) | n/a |
| FeederName | Unique feeder name (substation name + 4 digit feeder ID) | n/a |
| SubstationId | Substation ID (5-digits) | n/a |
| voltage_kv_clean | Rated voltage value  | kilovolt |
| phase_cnt | Phase number (1-phase or 3-phase) | n/a |
| voltage_src | Source for the cleaned voltage value (where `DRP_line` = the voltage was in the original data, `substation prefix group` = voltage filled from matched substation and feeder prefix ID, and `substation layer` = voltage from matched substation ID) | n/a |
| line_src | Source for the original line (where `DRP_line` = DRP line data, `LGP_line` = LGP line data) | n/a |
| Division | Division of the PG&E Distribution Planning Region | n/a |
| globalid | Unique line section ID | n/a |
| geometry | spatially defined geometric polyline of the distribution line section | n/a |

# Using this workspace 

* Clone or download this repository
* Create the conda environment from `environment.yml` & select this environment 
* Run `PGE_Distribution_Grid_Workflow.ipynb` to execute the full workflow
    * The notebook expects the same workspace structure (with Data and Scripts folders), so check the printed file paths before proceeding
    * Run all cells & provide the input cells when prompted:
        * **Division Name** Enter the PG&E Division name
        * **Project CRS** Enter a valid EPSG code, that uses meters. 26910 was used for the San Jose example 
    * Outputs will be the raw PG&E geopackages (saved to `Data/Raw`) and the cleaned distribution geopackage (saved to `Data/Processed`)
* To process another division, restart the kernel and rerun the notebook from the beginning 

# Limitations

This workflow was created for extracting San Jose distribution data. The workflow has been tested on other Divisions, but it will not perfectly clean every division. The voltage cleaning relies on their being sufficient substation voltage information, Divisions (like San Francisco) where a majority of substations are missing voltage data, will result in the cleaned dataset having higher percentages of missing voltage data. Always check the summary section for the final results.  

For my network model, next time I would start at a smaller scale, maybe with one or two feeders. Starting at a smaller scale would help me work through how to closer gaps in a way that is electrically logical. Ideally, I could try and build repair rules that could then be scaled to an entire division. However, it's also entirely possible that building a usefule network model isn't possible without more grid data, such as switches and transformer locations. Something I didn't really explore is if there are any tools in ArcGIS that could have helped with the topology, that could also be something to explore in the future. 

# AI Notes

AI (both Claude and ChatGPT) were used throughout this project for troubleshooting and code syntax (especially for making figures/maps). All code and outputs were reviewed before using any AI-generated suggestions. AI was also used heavily to support troubleshooting work on graph network process.   

