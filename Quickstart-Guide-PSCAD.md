# System Requirements
Developed with PSCAD release 5.0.1.0 (2022/05/05) with Python 3.7.2 (embedded) Dependent on python packages as specified in requirements.txt <br><br>
Since the script uses the embedded PSCAD python environment (**for now [#109](https://github.com/Energinet-AIG/PP-MTB/issues/109)**), the external packages cannot be installed and imported in the standard way. The easiest way around this is the following procedure:
1) Install Python 3.7.2
2) Install requirements from PSCAD requirements.txt into the python 3.7.2 installation (or a virtual environment). This can be done by executing “python -m pip install -r requirements.txt”.
3) Adapt the path in line 2 of execute.py so it points to the python 3.7.2 installations site-packages folder. The default path is `C:\Program Files\Python37\Lib\site-packages`.

# Preperation
  * Extract or copy all test bench files and your model (.pscx-file) into the same common folder on your PC.

  <p align="center">
    <img src="https://user-images.githubusercontent.com/122346803/215429426-7e41310a-3574-4d2a-a279-bea10f33193e.png" width="650" height="250">
  </p>

***

  * Fill in the model-specific information of the 'Input' sheet in the 'TestCases.xlsx' file.

  <p align="center">
    <img src="https://user-images.githubusercontent.com/122346803/213180821-fe34d1c5-56c0-4f8c-9ade-f4de46e6e821.png" width="1000" height="350">
  </p>

  _NOTE: '**ProjectName**' should be the same as the name of the specific model/project (**.pscx** file). Do not use any Danish special letters (Æ/æ, 
  Ø/ø, Å/å)._

# Model Setup in PSCAD
  * Open a workspace with all the models and libraries required for running simulations. This includes ETRAN libraries and any resources.
  * Load in the 'PP-MTB Library_Energinet_V**X**.**X**.pslx' into the workspace.
  * Load in the 'PP-MTB Execute_Energinet_V**X**.**X**.py'. Do this by right-clicking the Resources folder, click 'Add' -> 'Script\Apps (*.py, *.exe, 
  *.bat)'. 

  <p align="center">
    <img src="https://user-images.githubusercontent.com/122346803/215445028-d2f696c3-7096-4eab-b027-fb3f00783515.png" width="450" height="300">
  </p>

***

  * Disconnect and disable the power grid from POC in the model. Make sure to keep any measurements present at POC (_Shown below in the red 
  dotted box._). Otherwise the model might not work properly.

  <p align="center">
    <img src="https://user-images.githubusercontent.com/122346803/215446279-77dd51d7-3231-4d77-9b6c-697eabf9868d.png" width="1000" height="250">
  </p>

***

  * Copy the test bench from the 'PP-MTB Library_Energinet_V**X**.**X**.pslx' into the model. Do this by right-clicking the 'MTB V**XXX***' 
  and then right-click 'Definitions' -> 'Paste Special' -> 'Paste With Dependents' in the model.

  <p align="center">
    <img src="https://user-images.githubusercontent.com/122346803/215484450-ae152c09-808b-4f6a-9629-b6dd23944d9d.png" width="300" height="300">
    <img src="https://user-images.githubusercontent.com/122346803/215484576-e8369e0b-cb2e-4202-afb2-e8bb3ccf8738.png" width="500" height="300">
  </p>

  * When the test bench definition is copied into the model, connect the test bench to the model. This is done bt right-clicking the definition of the 
  MTB, copying it into the schematic and connect it to the rest of the model.

  <p align="center">
    <img src="https://user-images.githubusercontent.com/122346803/215489266-e788f07e-3f06-4655-a5b2-ee6d082ed1fc.png" width="400" height="350">
    <img src="https://user-images.githubusercontent.com/122346803/215487081-240f1fd3-bd67-4107-bafa-20ec184837e9.png" width="700" height="350">
  </p>

  <p align="center">
    <img src="https://user-images.githubusercontent.com/122346803/215490995-26fffcab-e58d-4925-ba16-002c638c8147.png" width="500" height="300">
  </p>

***

  * Cut the 'Plant Control' block from inside the 'Model Test Bench (MTB)' block and connect it to the PPC control signals of the model.

  <p align="center">
    <img src="https://user-images.githubusercontent.com/122346803/215492207-6a7eff3c-306c-45e2-a8e9-ee20bd881c8f.png" width="800" height="350">
  </p>

  <p align="center">
    <img src="https://user-images.githubusercontent.com/122346803/215491372-2dc8b625-5b14-4f4e-a6da-26e55a9e9944.png" width="1100" height="400">
  </p>

# Script Execution

  * Right-click the python script in the model and press 'Run' and the test bench will automatically run and plot the cases defined in
   'TestCases.xlsx'.

  <p align="center">
    <img src="https://user-images.githubusercontent.com/122346803/215493000-183e9ebc-931e-487e-81b0-954af4319bde.png" width="400" height="400">
  </p>

# Script Execution Finished

  * Once the script has finished and the simulation runs are complete, individual results can be view under 'Simulation Sets' -> 'PMR' -> 'Model Name' 
  with numbers corresponding to the rank of the case set in 'TestCases.xlsx'. Acces the MTB block to view different plots. Keep in mind, that this is 
  only possible until you close the application.

  <p align="center">
    <img src="https://user-images.githubusercontent.com/122346803/215498985-e4c64d12-c7e0-40fe-8254-fb2c49ceffe4.png" width="350" height="150">
  </p>

  * The test bench also creates a set of '.csv'- and corresponding '.inf'-files that can be used with the PP-MTB Plotter to plot the results and 
  optionally compare it with results from PowerFactory. These files are found under the folder 'Output'.

  <p align="center">
    <img src="https://user-images.githubusercontent.com/122346803/215713583-26477813-7ed9-4970-958c-43a57ded9c19.png" width="600" height="150">
  </p>

# Running individual cases without the script 
Individual cases can be run by replacing the "Rank#" components in both the "Model testbench (MTB)" and "Plant control" blocks with a constant integer with the desired case id.

![image](https://user-images.githubusercontent.com/115482471/216042998-40570d7a-e577-44c2-8fba-5802bb4188dc.png)
![image](https://user-images.githubusercontent.com/115482471/216042924-02697007-17c9-4cca-ad3c-0276f148ba98.png)