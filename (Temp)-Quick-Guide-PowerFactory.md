# System Requirements
  _Developed with PowerFactory 2022 SP3 with Python 3.8.8. Dependencies are listed in requirements.txt and can be installed by entering the command:_

  _python –m pip install –r requirements.txt_

_In the PC command window._ **Is this still the case?**

# Preperation
  * Extract or copy all test bench files and your model into a common folder on your PC and make a subfolder for Results and Measurement files used later on. 


  <p align="center">
    <img width="550" alt="folder" src="https://github.com/Energinet-AIG/PP-MTB/assets/150188403/9a722185-3e10-495d-acaa-2578a45412a3">
  </p>


***

  * Fill in the model-specific information of the ‘Settings’ sheet in the ‘TestCases.xlsx’ file.

  <p align="center">
 
<img width="700" alt="excel_settings" src="https://github.com/Energinet-AIG/PP-MTB/assets/150188403/144cb08f-ce37-4f05-beb0-4e9ab864e41f">

 </p>

***
  * Edit the config.ini file in PP-MTB folder by including a path to the testcases excel sheet (if you have not placed this sheet within the PP-MTB folder) and likewise for the results folder.
  > It is also possible to edit in the number of parallel computations, default value is 8.

  <p align="center">
 
<img width="1100" alt="excel_settings" src="https://github.com/Energinet-AIG/PP-MTB/assets/150188403/21d0c8a6-91e3-4859-b288-66543a4ed800">

 </p>


# Model Setup in PowerFactory
  * Right-click the Network Data folder in your PowerFactory model and Import PP-MTB.pfd from the common folder.

  <p align="center">
    <img src="https://user-images.githubusercontent.com/122346803/213182405-ca6c8813-d237-441d-9eac-67473fb828e7.png" width="300" height="300">
    <img width="765" alt="PF_import" src="https://github.com/Energinet-AIG/PP-MTB/assets/150188403/380c51ce-a0a2-4305-a09e-7f597a2dd37b">

  </p>

  _NOTE: The project must be inactive to import using this method._

***
  
  1. Activate the PP-MTB grid and replace the external grid with PP-MTB.

<p align="center">
    <img src="https://user-images.githubusercontent.com/122346803/213184378-fd677398-0682-4d44-8d6b-5a34219b9e64.png" width="400">
    <img width="700" alt="pq_connect" src="https://github.com/Energinet-AIG/PP-MTB/assets/150188403/29184c94-76ae-430e-9a26-b984be9284e5">
  </p>

***

  > Remember to deactivate the existing external grid, as well as any linked dynamic control used for the external grid, by leaving it Out of Service. Do this by selecting the elements and marking them as Out of Service.

  <p align="center">
    <img src="https://user-images.githubusercontent.com/122346803/213185351-b4a62bc2-c7b9-49ef-8a5b-4ea954be0bf0.png" width="700" height="250">
  </p>

  > Connect the cubicle at POC, formerly used for the external grid, to the element ”meas.ElmSind”. Copy the cubicle from the busbar used for the 
    external grid (Ctrl+C) and then paste the cubicle to the element ”meas.ElmSind”, Terminal j.

  <p align="center">
    <img src="https://user-images.githubusercontent.com/122346803/213185714-d5c09d3a-75c6-4261-bd79-1174a13d1b4c.png" width="550" height="300">
    <img src="https://user-images.githubusercontent.com/122346803/213185739-73f81b20-852e-4e7b-80cc-d20e2777f297.png" width="550" height="300">
  </p>

***

* Connect the reactive- and active power controllers from the model PPC to the MTB... how to do that:

> Open the MTB composite frame (this can be done by selecting "Mark in Graphic") and in the "User blocks" area insert the PPC active- and reactive power control block types.

  <p align="center">
<img width="1200" alt="MTB_Type_edit" src="https://github.com/Energinet-AIG/PP-MTB/assets/150188403/646b73cd-71be-4464-84e3-ded4a5670c5d">
</p>

> Select the controller type to place in the MTB Slot by selecting the slot and selecting the type from the model library. 
> Hereafter, manually change the signal wiring to connect the setpoints for P, Q, U, and PF controls to their respective inputs in the P- and Q-control blocks with signals from the plant references (circled in pink).

<p align="center">
    <img src="https://github.com/Energinet-AIG/PP-MTB/assets/150188403/74bd099e-cf38-4f7b-92aa-3f36016f8235" width="470">
    <img width="705" alt="pq_connect" src="https://github.com/Energinet-AIG/PP-MTB/assets/150188403/11241761-4ec0-45b3-a7ee-f33630f37d86">

  </p>

***
* Add the ElmDsl models for the P- and Q-control at the bottom of the Net Elements in the MTB composite model "MTB.ElmComp"

 <p align="center">
    <img src="https://github.com/Energinet-AIG/PP-MTB/assets/150188403/883c3064-bf03-41da-a6eb-b43b655c824d" width="700">
  </p>

 3. Edit the Initializer_script.ComDpl DPL script 
  > Add the Pcontrol and Qcontrol from the PPC to the external elements columns. 

<p align="center">
    <img src="https://github.com/Energinet-AIG/PP-MTB/assets/150188403/7f29b053-021a-4aa2-a9c7-fa9a65c0ea15" width="700" >
  </p>

 * Go to the "Script" tap in the "Initializer_script" and edit the Qcontrol parameters so that they correspond to the values in the model PPC. If the control values correspond to 1, 2, and 3 (in that order) nothing needs changing and the script should look like the picture on the left-hand side. If changes need to be made do as shown on the right-hand side:

<p align="center">
    <img src="https://github.com/Energinet-AIG/PP-MTB/assets/150188403/cf750f68-72c3-4964-b711-19ca87dd01ae" width="600">
    <img width="600" alt="pq_connect" src="https://github.com/Energinet-AIG/PP-MTB/assets/150188403/eecb28f6-df53-4bdf-9709-421f5fcdfc1f">

  </p>

**The next step can be done in two ways**

 * To initialize the testbench the first method is to use the initializer_qdsl.ElmQdsl. The Qdsl script is located in the MTB composite frame folder. It is put out of service and it should be "put in service" before running the test bench.

<p align="center">
    <img src="https://github.com/Energinet-AIG/PP-MTB/assets/150188403/cecced4b-e0c5-4786-a4d5-b1068455f856" width="600">
  </p>

 * Choose a script type from the MTB library that best fit the setup of the park model and fill in the data that is not "Set by Script" 

<p align="center">
    <img src="https://github.com/Energinet-AIG/PP-MTB/assets/150188403/567017a6-dd1c-4c31-8de0-9db7fb119cc9" width="800">
  </p>

 * Got to the load flow tap in the script and connect the respective network elements e.g. the park inverter (setting up the simplified model).

<p align="center">
    <img src="https://github.com/Energinet-AIG/PP-MTB/assets/150188403/845d6c69-cc40-4622-a7f6-5d219a0f9fce" width="800">
  </p>

**If this method causes problems the other method is explained below**

**----Will be added later 29/03----**

 * Lastly, edit the "execute.ComPython" script by selecting the python script "execute_pf.py" in the script tab.
  > The complete filepath must be defined in the field ‘Script file’. You can click the ‘…’ button and navitage to the execute_pf.py script.

<p align="center">
    <img src="https://github.com/Energinet-AIG/PP-MTB/assets/150188403/f32c298d-9368-4f8c-94ae-685aa8c25684" width="800">
  </p>

>OBS: There might be some issues with the script while setting up the plots and exporting the result files. To fix this, go to Tools > User Settings > Parallel Computing > Advanced. In this tab check the box "Transfer complete project to all processes".

<p align="center">
    <img src="https://github.com/Energinet-AIG/PP-MTB/assets/150188403/03844db2-4c6a-4aaa-840d-95ec6da96c3c" width="600">
  </p>

# Script Execution

  * Pressing Execute, the script does both simulation and plotting of results automatically. 
   
  _NOTE: When executing the script, active variations are consolidated, meaning all changes recorded in the active varitions will be applied to the 
  Network Data Folder. 

# Script Execution Finished

  * When the script is finished the output window should look like the snapshot below, with the text ”Python Script ‘execute’ succesfully executed” at 
    the bottom.

  <p align="center">
    <img src="https://user-images.githubusercontent.com/122346803/213193114-ce3c2985-3208-47c3-bd31-c084bbad1e2b.png" width="800" height="250">
  </p>

***

  * All results from the simulations are exported to the 'Results' folder as seen below, each with a unique ID to match the study case. All simulations can also be reviewed in PowerFactory through the study cases created by the test bench. 

  <p align="center">
    <img src="https://user-images.githubusercontent.com/122346803/213193933-cde39d60-3eec-46f7-812a-d43edee69975.png" width="550" height="300" 
    align="top">
    <img src="https://user-images.githubusercontent.com/122346803/213193918-4fa13376-99a7-414e-89ad-3441e058e8ab.png" width="450" height="450">
  </p>

  * The test bench also creates a set of '.csv'-files that can be used with the PP-MTB Plotter to plot the results and optionally compare them with the 
  results from PSCAD. These can also be found in the 'Results' folder.


# Common mistakes

  * Make sure that the P- and Q-control blocks are from the PPC and not from i.e. an inverter 

