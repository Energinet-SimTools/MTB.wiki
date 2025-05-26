Welcome to the MTB wiki,

**MTB** (**M**odel **T**est **B**ench) is a test bench for automation of custom simulations in both PowerFactory and PSCAD with external visualizing of results. The MTB is meant as a tool to help guide facility owners in checking simulation and plant performance of RMS- and EMT-models in the context of the Danish grid code and the requirements for simulation models. Three sets of predefined cases are available based on the RfG (Requirements for Generators), DCC (Demand Connection Code) and unit-testing, with the option to add custom cases for further testing. The cases will differ depending on the nominal power of the plant and the voltage level to match the cases with either a DSO- or a TSO-connection. 


<p align="center">
<img src="https://github.com/user-attachments/assets/2264d07d-e99f-46ab-bbb1-4dceddcc614b" width="800" height="210">
</p>

_**Note:** It is not a requirement to utilize the MTB when delivering models to Energinet, the use of the tool does not ensure or guarantee a model's compliance with the requirements neither; the tool is available for public use to investigate model compliance, but it is still the responsibilty of the plant owner, that models are compliant with the requirements applicable at any time and not with the tool itself. Please take your time and go through the MTB [README](https://github.com/Energinet-AIG/MTB/blob/main/README.md). This contains a lot of information regarding requirements, contribution, contacts and more._

# Quickstart Guides
  To get started, make use of the quickstart guides below to setup and run the MTB in both PowerFactory and PSCAD.

  The 'testcases.xlsx' document should be configured firstly, for a description of this configuration, follow the quickstart guide below.

>  * [Quickstart Guide Excel](https://github.com/Energinet-AIG/MTB/wiki/1.-Quickstart-Guide-Excel)

  After 'testcases.xlsx' is configured with model-specific information continue by setting up the test bench for PowerFactory and/or PSCAD. 
  Follow the quickstart guides for either below.

>  * [Quickstart Guide PowerFactory](https://github.com/Energinet-AIG/MTB/wiki/2.-Quickstart-Guide-PowerFactory)
>  * [Quickstart Guide PSCAD](https://github.com/Energinet-AIG/MTB/wiki/3.-Quickstart-Guide-PSCAD)

_**Note:** An example setup of the MTB for both PowerFactory and PSCAD can be found in the folder [setup_examples](https://github.com/Energinet-AIG/MTB/tree/main/setup_examples). These are purely examples to showcase the setup of the MTB and the models used are not in any way representative of a compliant model or plant._


  After running the MTB in PowerFactory and/or PSCAD, you can make use of the integrated Plotter tool for plotting the results. 
  Follow the quickstart guide below.

> * [Quickstart Plotter](https://github.com/Energinet-AIG/MTB/wiki/4.-Quickstart-Guide-Plotter)

# Utility Scripts

A number of utility scripts were added to the MTB to assist with model evaluation. They are:

## Get and compare cable and transformer data between PowerFactory and PSCAD
* PowerFactory wrapper – ”Get Component Data.pfd” 
* External Python scripts – ”get_component_data_from_powerfactory.py” & ”compare_component_data_with_pscad.py”

## Get all the checksums for the DSL encrypted models
* PowerFactory wrapper – ” Get DSL Checksums.pfd”
* External Python script – ”get_dsl_checksums_from_powerfactory.py”

## Get all relay data from PowerFactory
* PowerFactory wrapper – ”Get Relay Data.pfd”
* External Python script – ”get_relay_data_from_powerfactory.py”

## Perform general checks on the PowerFactory model
* PowerFactory wrapper – ”Check PowerFactory Model.pfd”
* External Python script – ”check_powerfactory_model.py”
