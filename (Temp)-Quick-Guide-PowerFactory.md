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
  
  * Activate the PP-MTB grid.

  <p align="center">
    <img src="https://user-images.githubusercontent.com/122346803/213184378-fd677398-0682-4d44-8d6b-5a34219b9e64.png" width="300" height="300">
  </p>

***

  * Replace the external grid with PP-MTB.

  > Deactivate the existing external grid, as well as any linked dynamic control used for the external grid, by leaving it Out of Service. Do this by 
    selecting the elements and marking them as Out of Service.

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
**---------Ændring mangler nedefter 13/02---------**
**---------Nye ændringer, ikke gennemtjekket------**

* Connect the reactive- and active power controllers from the model PPC to the MTB... how to do that:

> Open the MTB composite frame (this can be done by selecting "Mark in Graphic") and in the "User blocks" area insert the PPC active- and reactive power control block types.

  <p align="center">
<img width="1200" alt="MTB_Type_edit" src="https://github.com/Energinet-AIG/PP-MTB/assets/150188403/646b73cd-71be-4464-84e3-ded4a5670c5d">
</p>

> Select the controller type to place in the MTB Slot by selecting the slot and selecting the type from the model library. 
> Hereafter, manually change the signal wiring to connect the setpoints for P, Q, U, and PF controls to their respective inputs in the P- and Q-control blocks with signals from the plant references (circled in pink).

<p align="center">
    <img src="https://github.com/Energinet-AIG/PP-MTB/assets/150188403/74bd099e-cf38-4f7b-92aa-3f36016f8235" width="500">
    <img width="765" alt="pq_connect" src="https://github.com/Energinet-AIG/PP-MTB/assets/150188403/11241761-4ec0-45b3-a7ee-f33630f37d86">

  </p>

***
* Add the ElmDsl models for the P- and Q-control at the bottom of the Net Elements in the MTB composite model "MTB.ElmComp"

 <p align="center">
    <img src="https://github.com/Energinet-AIG/PP-MTB/assets/150188403/883c3064-bf03-41da-a6eb-b43b655c824d" width="700">
  </p>


**-------- Newest Edits 21/03 --------**


  * Define a path in the scripts to point to the actual python scripts in the common folder with the matching name (e.g. execute.ComPython = execute.py).

  > When referring to the scripts, it is the following three under the PP-MTB folder.

  <p align="center">
    <img src="https://user-images.githubusercontent.com/122346803/213187835-eb92f5e2-5297-4e33-b41f-50036660ef3d.png" width="500" height="175">
  </p>

  > The complete filepath must be defined in the field ‘Script file’ then click the ‘…’ button and navitage to the execute.py script you copied or 
    extracted to a common folder earlier and repeat for the other two scripts as well.

  <p align="center">
    <img src="https://user-images.githubusercontent.com/122346803/213187854-6769e05f-e9e6-450a-947c-2eef0f4f67f5.png" width="600" height="200">
  </p>

***

  * Setup the execute.ComPython script Basic Options.

  <p align="center">
   <img src="https://github.com/Energinet-AIG/PP-MTB/assets/150188403/5d612b9a-bcfb-4a85-98fa-2b1d96b64911" width="700">
  </p>

  <p align="center">
    <img src="https://github.com/Energinet-AIG/PP-MTB/assets/150188403/fb6a736b-464d-49e0-a2e7-b294309842c5" width="600">
  </p>


# Script Execution

  * Pressing Execute, the script does both simulation and plotting of results automatically. 
   
  _NOTE: When executing the script, active variations are consolidated, meaning all changes recorded in the active varitions will be applied to the 
  Network Data Folder. If you are executing the script with active variations, we suggest you always make use of the scripts functionality to create a 
  backup via the parameter 'backup'. This is one of the reasons the backup-functionality is implemeneted, enabling you to roll back to the version of 
  your model, created prior to the changes made by the test bench._

  <p align="center">
<img width="700" alt="execute" src="https://github.com/Energinet-AIG/PP-MTB/assets/150188403/a10b1990-a1a3-4ca0-b535-5e178a73a78e">
  </p>

# Script Execution Finished

  * When the script is finished the output window should look like the snapshot below, with the text ”Python Script ‘execute’ succesfully executed” at 
    the bottom.

  <p align="center">
    <img src="https://user-images.githubusercontent.com/122346803/213193114-ce3c2985-3208-47c3-bd31-c084bbad1e2b.png" width="800" height="250">
  </p>

***

  * All results from the simulations are exported to the 'Results' folder as seen below, each with a unique ID to match the study case, for a total of 32 
    if all cases are run. All simulations can also be reviewed in PowerFactory through the 32 study cases created by the test bench. 

  <p align="center">
    <img src="https://user-images.githubusercontent.com/122346803/213193933-cde39d60-3eec-46f7-812a-d43edee69975.png" width="550" height="300" 
    align="top">
    <img src="https://user-images.githubusercontent.com/122346803/213193918-4fa13376-99a7-414e-89ad-3441e058e8ab.png" width="450" height="450">
  </p>

  * The test bench also creates a set of '.csv'-files that can be used with the PP-MTB Plotter to plot the results and optionally compare them with the 
  results from PSCAD. These can also be found in the 'Results' folder.

# Rerunning Cases without new Setup

  If you need to run the simulations again, it is possible to do it quickly without setup of each individual plot again. Simply set the script parameter 
  "setup" to 0 and execute the script again. Other parameters can also be set to change the run, for example, the parameter "export" toggles whether or 
  not the plots are exported, the parameter "backup" toggles if a PowerFactory backup will be made and so on.

  <p align="center">
    <img src="https://github.com/Energinet-AIG/PP-MTB/assets/150188403/8f2f7d28-f767-415a-b41e-26494e0d1aee" height="600">
  </p>

# Common mistakes

  * Make sure that the P- and Q-control blocks are from the PPC and not from i.e. an inverter 

