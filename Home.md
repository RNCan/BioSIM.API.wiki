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
