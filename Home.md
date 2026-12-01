# BioSIM.API (v0.1.3)

**Interface of the BioSIM API Weather Generators and Simulation Models**

Provides tools to run temperature-driven simulation models, generate regional weather forecasts, and analyze seasonal biology events using the BioSIM Web API.

The BioSIM.API package is meant to provide a interface to the BioSIM Web API that implements the [BioSIM application](https://cfs.nrcan.gc.ca/projects/133) developed by the Canadian Forest Service.
---

## Function Reference

| Function | Description |
| :--- | :--- |
| [[BioSIMExecute]] | Generate a meteorological time series and apply a model. |
| [[BioSIMModelDefaultParameters]] | Provide default parameters for a particular model |
| [[BioSIMModelHelp]] | Provide help for a particular model |
| [[BioSIMModelList]] | Return the list of models available in BioSIM |
| [[BioSIMNormals]] | Return the monthly normals for a period |
| [[convert_param_to_string]] | Utility function to convert default parameter list into input parameters string |
| [[is_valid_CCModel]] | Utility function to verify location |
| [[is_valid_location]] | Utility function to verify location |
| [[is_valid_period]] | Utility function to verify location |
| [[is_valid_RCP]] | Utility function to verify location |
| [[is_valid_source]] | Utility function to verify location |
| [[PlotGypsyMoth]] | plot a graphic of gypsy moth phenology model |
| [[PlotSpruceBudworm]] | plot a graphic of spruce budwrom phenology model |
## Documentation and references


R. Saint-Amant and Fortin, M. 2026. Package BioSIM.API. Latest version can be find here: [View the PDF Manual](https://github.com/RNCan/BioSIM.API/tree/main/docs/BioSIM_API_Manual.pdf)


Fortin, M., J.-F. Lavoie, J. Régnière and R. Saint-Amant. 2022. A Web API for weather generation and pest development simulation in North America. Environmental Modelling & Software 157: 105476 doi: [10.1016/j.envsoft.2022.105476](https://doi.org/10.1016/j.envsoft.2022.105476) (Open Access)

## Status of the Web API

From time to time, the Web API has to go offline for maintenance. Please visit https://github.com/RNCan/BioSimClient_CSharp/wiki#news to get aware of planned maintenance windows as well as the current status of the Web API. 



## How to get the sources

Enter the following line in a command line to clone the repository in a subfolder "bioSIM_API":

~~~
git clone https://github.com/RNCan/BioSIM.API BioSIM_API
~~~


## How to install the BioSIM.API package in R

### Install latest version from GitHub

**Install latest version of the BioSIM.API package can be installed from GitHub:**

~~~R
# unload BioSIM.API if loaded
if ("package:BioSIM.API" %in% search()) 
{
  detach("package:BioSIM.API", unload = TRUE)
}


# Install 'remotes' only if it is not already installed
if (!requireNamespace("remotes", quietly = TRUE)) 
{
	install.packages("remotes", repos = "https://cloud.r-project.org", lib = .libPaths()[1])
}

library(remotes)
install_github("RNCan/BioSIM.API")
~~~


### Install oldest version from GitHub (alternative)
**Alternatively, an oldest version of the BioSIM.API package can be installed from GitHub:**

~~~R
# unload BioSIM.API if loaded
if ("package:BioSIM.API" %in% search()) 
{
  detach("package:BioSIM.API", unload = TRUE)
}


# Install 'remotes' only if it is not already installed
if (!requireNamespace("remotes", quietly = TRUE)) 
{
	install.packages("remotes", repos = "https://cloud.r-project.org", lib = .libPaths()[1])
}



library(remotes)
remotes::install_url("https://github.com/RNCan/BioSIM.API/releases/download/v0.1.3/BioSIM.API_0.1.3.tar.gz", lib = .libPaths()[1])
~~~




## Examples

The package includes two examples:
~~~R
#load the package
library(BioSIM.API)
~~~

~~~R
#Gypsy Moth phenology example by graphic
Loc <- data.frame(Name="Somewhere", Latitude=46, Longitude=-76);
Year <- as.numeric(format(Sys.Date(), "%Y"))+1;
PlotGypsyMoth(Loc, Year);
~~~

<img src="https://github.com/RNCan/BioSIM.API/wiki/GypsyMothExample.svg" alt="spruceBudwormExampleWithTitle" width="750"/>


~~~R
#Spuce Budworm phenology example by graphic
Loc <- data.frame(Name="Somewhere", Latitude=46, Longitude=-76);
Year <- as.numeric(format(Sys.Date(), "%Y"))+1;
PlotSpruceBudworm(Loc, Year);
~~~

<img src="https://github.com/RNCan/BioSIM.API/wiki/SpuceBudwormExample.svg" alt="spruceBudwormExampleWithTitle" width="750"/>


## Known issues 

1. The client sends http requests to BioSIM Web API. These requests are not encrypted, so that they can be visible to a third party. If the network policy of your organization does not allow for http requests (as in the NRCAN network), the client will not work. We are currently working on the implementation of secured (https) requests.

# Version history

Date | Version released | Features and bugs fixed | Comments
---------- | ---------- | ---------- | ------ 
2026-12-01 | [0.1.3](https://sourceforge.net/projects/biosimclient.mrnfforesttools.p/files/BioSIM_1.0.5.tar.gz/download) | Bug [#BioSimJava2](https://github.com/RNCan/BioSimClient_Java/issues/2)
