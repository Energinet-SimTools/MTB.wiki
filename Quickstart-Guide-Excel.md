# Overview

TestCases.xlsx are used as reference for the toolbox to obtain model information and on how to setup cases. 32 general cases are premade, with the option to disable as many as needed and to add others aswell. TestCases.xlsx consist of the following sheets that are all explained in depth on the coming sections:
* Input
* Cases
* PSCAD Compilers

# Input 
<p align="left">
  <img src="https://user-images.githubusercontent.com/122346803/213195914-c68b64da-42b1-4323-8294-51c94414e06e.png" width="600" height="50">
</p>

The Input sheet contains model-specific information as seen below. For PowerFactory, only the columns from B-J are important. For PSCAD the columns K-N are also important. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/122346803/213196793-6d4589f7-3f63-4cf7-97da-aa1b309ad7f6.png" width="1200" height="200">
</p>

# Cases
<p align="left">
  <img src="https://user-images.githubusercontent.com/122346803/213197180-c679bf47-8c81-4bc5-8bbd-a14eff60b96b.png" width="600" height="50">
</p>

The Cases sheet contains data to setup each case. Rows represent individual cases and the columns specify the setup of each of those cases. More rows can be added to run user-defined cases. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/122346803/213197404-e5e15814-83bf-4412-a1a5-7d227d0da069.png" width="500" height="300">
  <img src="https://user-images.githubusercontent.com/122346803/213197419-0a7934f5-3713-46cd-88fb-4967e2c0ed4b.png" width="600" height="300">
</p>

## Example

As an example, case 16 (Rank, column C) is made to demonstrate the models ability to comply with the FRT curve below.

<p align="center">
  <img src="https://user-images.githubusercontent.com/122346803/213197834-050f3b59-6fac-49b9-83e7-ca4f5fafea4c.png" width="600" height="400">
</p>

<p align="center"> Bilag 1.C ROBUSTHEDSKRAV FOR ELPRODUKTIONSANLÆG (RfG), 17-06-2018 </p>


> Firstly, the case is active (Included, column D) and will control the magnitude of the voltage source (VSVoltCtrl, column N) throughout the case. Active power is initialized to 1 p.u. (P0, column E) with reactive power controlmode, Qmode = 0 (Qmode, column F). In this case this is equal to reactive power setpoint control, which can be specified in the Input-sheet. The reactive power is then initialized to 0 (InitValue, column G). 
>
> Only VSVoltCtrl, column N is activated while column H, I, M and O are deactivated, as 0. Since the case seeks to control the voltage, there is no need for simulating a fault, so columns J, K and L are also left deactivated, as 0. 
>
> The grid impedance is then scaled to near nothing (GridImped, column P) and the total simulation time is set to 6,5 seconds (Tstop (s), column Q). 

<p align="center">
  <img src="https://user-images.githubusercontent.com/122346803/213202582-a75a344b-b656-4e0d-869a-eb0b5a4995b6.png" width="800" height="50">
</p>

> The voltage magnitude of the voltage source is then controlled throughout the simulation in a pattern defined like the FRT curve on the right. This is done by specifying the key points of the curve in the value sets in column R - AL. 
> * The first point (C1start + C1setpoint + C1ramp, columns R, S and T) starts at the time 3 seconds, drops the voltage to 0,15 p.u. with no ramp, i.e. as a step. 
> * Next point (C2start + C2setpoint + C2ramp, columns U, V and W) starts at the time 3,25 seconds and starts ramping the voltage from the setpoint 0.15 p.u. by 0.6 p.u per second. 
> * The final point (C3start + C3setpoint + C3ramp, columns X, Y and Z) starts at 4,5 seconds with a voltage setpoint of 0.9 p.u. with no ramp. Since this is the final point, the voltage will stay unchanged until end of simulation.

<p align="center">
  <img src="https://user-images.githubusercontent.com/122346803/213202554-d4c301b7-23be-49c0-a86b-5931f74236a7.png" width="1000" height="80">
</p>

# PSCAD Compilers
<p align="left">
  <img src="https://user-images.githubusercontent.com/122346803/213203253-135a4df5-4283-4884-bbb7-2aa60032b32d.png" width="600" height="50">
</p>

The PSCAD Compilers sheet contains additional information on the different PSCAD compilers. The figure below shows the different PSCAD compilers that are usable. The notes are not relevant outside of Energinet and are meant as a note for internal users.

<p align="center">
  <img src="https://user-images.githubusercontent.com/122346803/213203331-ef0560ce-e67a-4da2-b43f-9635b2d4de54.png" width="800" height="300">
</p>

