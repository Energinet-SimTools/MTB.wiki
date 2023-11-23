# Overview

TestCases.xlsx is used as the model-independent toolbox interface for you to input model-specific information and set up the different cases. The file contains **XX** premade cases used by Energinet to review models, with the option to add or disable cases as needed. TestCases.xlsx consists of the following sheets that are all explained in depth in the coming sections:
* Input
* Area values
* Cases
* datavalidation

# Input 
<img src="https://github.com/Energinet-AIG/PP-MTB/assets/122346803/15cd4815-45e7-4acb-8f14-d472e7777b10" align="left" width="506" height="850">
<p align="left">
<br/> 
    The Input sheet is your interface to input model-specific information. 
<br/> <br/>
    Most of the inputs are pretty self-explanatory.
<br/> <br/>
    The project name must not contain any spaces as this causes an error in the plotter Python script as it cannot find the output files. 
<br/> <br/> <br/>
    There are three types of SCR and corresponding X/R-ratios:
  <br/>
    &emsp;- min, corresponding to the minimum short-circuit level
  <br/>
    &emsp;- tuning, corresponding to an intermediate short-circuit level between the minimum and the maximum short-circuit level. If you wish not to use these tuning parameters leaving them blank will result in the PP-MTB omitting them from the simulation.  
  <br/>
    &emsp;- max, corresponding to the maximum short-circuit level
  <br/>
    The SCR- and X/R tuning are used to evaluate the model's voltage control mode during a more usual operation scenario. (mere forklaring måske?)
<br/> <br/> <br/> <br/>
    PSCAD Timestep and Volley are PSCAD-specific. 
  <br/>
    The Volley dictates how many parallel simulations can be run at a time for PSCAD. (Er dette noget e skal tænke over ift. deres egen computers ydeevne/processorkraft (hvis det er de rigtige ord?)?)
<br/> <br/> <br/> <br/> <br/>
    The inputs below the red line are all settings of the park voltage- and frequency protection.
  <br/>
    These are used in specific predefined cases to evaluate the modeled protection and if it corresponds to the input settings.

</p>
<br clear="left"/>

# Area values
<img src="https://github.com/Energinet-AIG/PP-MTB/assets/150188403/84ad5edd-d2ba-4240-89e2-90caa9a2c917" align="left" width="700" height="700">

<p align="left">
<br/>
The Area sheet contains the specific data for the two connection areas in Denmark. In the selected column you can see what area you have picked from the drop-down selection in the "Input" sheet by the "Area" row and based on the voltage values given the relevant column in the "Area" sheet is selected. 
</p>
<br clear="left"/>

# Cases
<p align="left">
  <img src="https://github.com/Energinet-AIG/PP-MTB/assets/150188403/5d45c2f8-78ef-4970-9383-1e8413a41c82" width="500" height="40">
</p>

The Cases sheet contains data to set up each case. Rows represent individual cases and the columns specify the setup of each of those cases. More rows can be added to run user-defined cases. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/122346803/213197404-e5e15814-83bf-4412-a1a5-7d227d0da069.png" width="500" height="300">
  <img src="https://user-images.githubusercontent.com/122346803/213197419-0a7934f5-3713-46cd-88fb-4967e2c0ed4b.png" width="600" height="300">
</p>

## Example

As an example, case 30 (Rank, column C) is made to demonstrate the model's ability to step reactive power.

> Firstly, the case is active (Included, column D) and will control the reactive power reference signal (QrefCtrl, column I) throughout the case. Active power is initialized to 1 p.u. (P0, column E) with reactive power controlmode, Qmode = 0 (Qmode, column F). In this case, Qmode = 0 corresponds to reactive power setpoint control, this is specified in the Input sheet. The reactive power is then initialized to 0 (InitValue, column G). 
>
> Only ´QrefCtrl, column I is activated while columns H, M, N, and O are deactivated (= 0). Since the case seeks to control the reactive power setpoint, there is no need for simulating a fault, so columns J, K, and L are also deactivated (= 0). 
>
> The grid impedance is then scaled to 1 (GridImped, column P), and the total simulation time is set to 145 seconds (Tstop (s), column Q). 

<p align="center">
  <img src="https://user-images.githubusercontent.com/122346803/221859202-22e0834d-6a51-4b4c-966c-3efd3a6f7e6a.png" width="800" height="50">
</p>

> The reactive power setpoint is then controlled throughout the simulation, in this case only in the negative direction. This is done by specifying setpoints in the value sets in column R - AL. 
> * The first point (C1start + C1setpoint + C1ramp, columns R, S and T) starting at the time 3 seconds, drops the reactive power setpoint to -0.1 p.u. with no ramp, i.e. as a step. 
> * Next point (C2start + C2setpoint + C2ramp, columns U, V and W) starts at the time 40 seconds and drops the setpoint to -0.2 p.u. also with no ramp. 
> * Next point (C3start + C3setpoint + C3ramp, columns X, Y and Z) starts at the time 75 seconds and further drops the setpoint to -0.3 p.u. with no ramp.
> * The final point (C4start + C4setpoint + C4ramp, columns AA, AB and AC) starts at 110 seconds, returning the reactive power setpoint to 0 p.u. in a step. Since this is the final point, the setpoint will stay unchanged until the end of the simulation.

<p align="center">
  <img src="https://user-images.githubusercontent.com/122346803/221860819-3cbaae22-7034-4951-9d39-cfcb7c5cc5e7.png" width="1100" height="80">
</p>

# PSCAD Compilers
<p align="left">
  <img src="https://user-images.githubusercontent.com/122346803/221858372-f2039a45-33b5-4c57-b836-a9c0e5293404.png" width="500" height="40">
</p>

The PSCAD Compilers sheet contains additional information on the different PSCAD compilers. The figure below shows the different PSCAD compilers that are usable.

<p align="center">
  <img src="https://user-images.githubusercontent.com/122346803/221858477-f0a90357-f4c5-4fc6-9b77-32fdf47d6887.png" width="700" height="250">
</p>
