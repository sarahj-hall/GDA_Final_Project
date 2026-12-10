The project repo README file has a more thorough discussion about the project: https://github.com/sarahj-hall/GDA_Final_Project

##PG&E Distribution Grid Exploration##

This project explores PG&E distribution grid data provided through the Grid Resource Integration Portal. 

My original goal was to create a network model of San Jose's distribution grid, which could be used in a future workflow exploring power outages and critical service access. Unfortunately, I ran into major connectivity issues when building the network model, so I pivoted due to time constraints.

My finished product is a complete geoprocessing workflow notebook (`PGE_Distribution_Grid_Workflow.ipynb`) that can be used to download distribution data from PG&E for a specific Division in California, create a complete distribution grid dataset with cleaned missing voltages, and produces summary figures and maps. This project could be taken in many different paths in the future, but one idea is to compile and compare summary statistics on all PG&E divisions. It would require tweaking my final workflow to run through each division and capture results into a dataframe. The data cleaning process was also designed around San Jose, so there are other improvements that could be incorporated to improve success rates for other Districts.

I still include the network building notebook in this workspace. It has an overview of the challenges I faced and the troubleshooting steps I initially tried. It also provides a basis for completing a network model in the future with more troubleshooting.
