# GDA_Final_Project
This workspace holds files for the final project completed for ENVIRON859 Geospatial Data Analytics at Duke University.

Completed by Sarah Hall
sarah.j.hall@duke.edu
Fall 2026

# PG&E Distribution Grid Analysis 
This project explores PG&E distirbution grid data provided through the Grid Resource Integration Portal (https://www.pge.com/assets/pge/docs/about/doing-business-with-pge/pge-grip-user-guide.pdf).

The original goal was to create a network model of San Jose's distribution grid, which could be used in a future workflow exploring power outages and critical service access. Unfortunately, I ran into major connectivity issues when building the network model, so pivoted to exploring which parts of the grid are most exposed to climate hazards.

I include the network building notebook in this workspace. It has an overview of the challenges I faced and the troubleshooting steps I intially tried. It still provides a basis for completing a network model in the future with more troubleshooting. 

# Workspace Structure

- `Data/Raw` - original source datasets (created in `Data_Import.ipynb`, note these are not pushed to github due to size limitations)
- `Data/Processed` - cleaned datasets used for analysis (created in `Data_Cleaning.ipynb`)
- `Scripts/` - Jupyter notebooks for data import, cleaning, and exploration  

| Folder / File | Description |
|---|---|
| `Data/Raw/` | Original source datasets. (created in `Data_Import.ipynb`, note these are not pushed to github due to size limitations) |
| `Data/Processed/` | Cleaned datasets used for analysis (created in `Data_Cleaning.ipynb`) |
| `Scripts/` | Notebooks for data import, cleaning, exploration, and network exploration. |
| `environment.yml` | Conda environment definition used to install project dependencies. |
| `README.md` | Project overview, setup instructions, and workflow. |

# Data MetaData 

## Cleaned Dataset

The cleaned distribution dataset for San Jose is: `Data/Processed/San_Jose_Distribution_Clean_Voltage.gpkg`

Each row represents a distribution line section (a distribution feeder is made of of many line sections). 

| Variable Name | Description | Units
|---|---|---|
| FeederId | Unique feeder ID (5-digit substation ID + 4 digit feeder ID) | n/a |
| FeederName | Unique feeder name (substation name + 4 digit feeder ID) | n/a |
| SubstationId | Substation ID (5-digits) | n/a |
| voltage_kv_clean | Rated voltage value  | kilovolt |
| phase_cnt | Project overview, setup instructions, and workflow. | n/a |
| voltage_src | Project overview, setup instructions, and workflow. | n/a |
| Division | Division of the PG&E Distribution Planning Region | n/a |
| globalid | Unique line section ID | n/a |
| geometry | spatially defined geometric polyline of the distribution line section | n/a |

Spatially defined geometric polygon of the prescribed fire burn area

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

# Using this workspace 

1. Clone or download this repository
2. Run `Data_Import.ipynb` to download the required raw datasets (selecting your desired district)
3. Generate the cleaned dataset using `Data_Cleaning.ipynb`
4. Create the exploratory outputs using the cleaned dataset in `.ipynb`


