# Preperation

The PP-MTB plotter is a simple tool that allows plotting of generated RMS and EMT results. 

To use it, locate and move the generated RMS (.csv) and/or EMT (.csv and .inf) result files to the PP-MTB plotter folder. 
Multiple sets of results can be added, but the path needs to be defined in the config.ini file. This file contains the following parameters:

  <p align="center">
    <img src="https://user-images.githubusercontent.com/122346803/216973676-63256867-f611-4fe2-b020-0cd21bd45912.png" width="950" height="350">
  </p>

The file figureSetup.csv is used to configure individual plots. Three EMT and RMS signals can be specified in each plot. Names of signals should be as they are in the .csv header for RMS and in the "Desc" attribute of the .inf file for EMT. This file contains the following parameters: 

  <p align="center">
    <img src="https://user-images.githubusercontent.com/122346803/216976627-04eae65f-b159-4d6a-81af-1ee5ad66e3d3.png" width="1100" height="300">
  </p>

# Script Execution and Results

Execute the script and find the results in the results folder defined in the config.ini file (default: PP-MTB\Plotter\results). The results should look similar to the example below.

 <p align="center">
    <img src="https://user-images.githubusercontent.com/122346803/216977160-6f93033a-064b-4166-b274-c1ee2b8d8cd7.png" width="1300" height="1000">
  </p>
