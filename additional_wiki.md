## Documentation and references


R. Saint-Amant and Fortin, M. 2026. Package BioSIM.API. Version 0.1.2. [PDF documentation](https://github.com/RNCan/BioSIM.API/tree/main/docs/BioSIM.API_0.1.2.pdf)

Fortin, M., J.-F. Lavoie, J. Régnière and R. Saint-Amant. 2022. A Web API for weather generation and pest development simulation in North America. Environmental Modelling & Software 157: 105476 doi: [10.1016/j.envsoft.2022.105476](https://doi.org/10.1016/j.envsoft.2022.105476) (Open Access)

## Status of the Web API

From time to time, the Web API has to go offline for maintenance. Please visit https://github.com/RNCan/BioSimClient_CSharp/wiki#news to get aware of planned maintenance windows as well as the current status of the Web API. 

## Introduction

The BioSIM package is meant to provide a connection to a Web API that implements the [BioSIM](https://cfs.nrcan.gc.ca/projects/133) application developed by the Canadian Forest Service. 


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

The package includes two locations in a data.frame object called twoLocationsInSouthernQuebec. These two locations can be accessed as follows:

~~~R
library(BioSIM)
locations <- BioSIM::twoLocationsInSouthernQuebec
print(locations)
~~~

~~~R
  KeyID   Name Latitude Longitude Elevation
1     1 Quebec    46.87    -71.25       114
2     2  Sorel    46.03    -73.12        15
>
~~~

## Known issues 

1. The client sends http requests to BioSIM Web API. These requests are not encrypted, so that they can be visible to a third party. If the network policy of your organization does not allow for http requests (as in the NRCAN network), the client will not work. We are currently working on the implementation of secured (https) requests.

# Version history

Date | Version released | Features and bugs fixed | Comments
---------- | ---------- | ---------- | ------ 
2024-08-12 | [1.0.5](https://sourceforge.net/projects/biosimclient.mrnfforesttools.p/files/BioSIM_1.0.5.tar.gz/download) | Bug [#BioSimJava2](https://github.com/RNCan/BioSimClient_Java/issues/2)
2023-06-15 | [1.0.4](https://sourceforge.net/projects/biosimclient.mrnfforesttools.p/files/BioSIM_1.0.4.tar.gz/download) | Bug [#GH5](https://github.com/RNCan/BioSimClient_R/issues/5) | Server message is no longer displayed after each function call.
2023-06-11 | [1.0.3](https://sourceforge.net/projects/biosimclient.mrnfforesttools.p/files/BioSIM_1.0.3.tar.gz/download) | Bug [#GH2](https://github.com/RNCan/BioSimClient_R/issues/2) and Feature [#GH3](https://github.com/RNCan/BioSimClient_R/issues/3) | Observed normals for 1991-2020 are now available. Using citation("BioSIM") now provides the appropriate reference for citation.
2022-02-10 | [1.0.0](https://github.com/RNCan/BioSimClient_R/releases/download/v1.0.0/BioSIM_1.0.0.tar.gz) | Bugs [#40](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/40/), [#41](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/41/) | Refactoring to comply with the new server implementation in C#
2021-10-28 | [0.3.0-41](https://sourceforge.net/projects/biosimclient.mrnfforesttools.p/files/BioSIM_0.3.0-41.tar.gz/download) | Bug [#39](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/39/) | Deprecating function getModelOutput and creating new generateModelOutput function with better signature.
2021-06-07 | [0.3.0-38](https://sourceforge.net/projects/biosimclient.mrnfforesttools.p/files/BioSIM_0.3.0-38.tar.gz/download) | Features [#13](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/13/), [#15](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/15/), [#16](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/16/), [#18](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/18/), [#21](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/21/), [#22](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/22/), [#23](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/23/), [#25](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/25/), [#26](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/26/), [#30](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/30/), [#37](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/37/) and Bugs [#19](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/19/), [#24](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/24/), [#31](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/31/), [#34](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/34/) | Internal handling of the variables, adding a configuration function, adding a replication argument for the model in the modelOutput function. Now depends on J4R 1.1.0.
2020-08-27 | [0.2.0](https://sourceforge.net/projects/biosimclient.mrnfforesttools.p/files/BioSIM_0.2.0-13.tar.gz/download)  | Features [#4](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/4/), [#5](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/5/), [#6](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/6/), [#7](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/7/), [#8](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/8/), [#9](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/9/), [#10](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/10/), and [#11](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/11/) and Bug [#12](https://sourceforge.net/p/mrnfforesttools/biosimclient/tickets/12/) | 
2020-05-06 | 0.1.0  | | First stable version