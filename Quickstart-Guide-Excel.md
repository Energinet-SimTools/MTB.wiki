## ### # Overview

TestCases.xlsx are used as reference for the toolbox to obtain model information and on how to setup cases. 32 general cases are premade, with the option to disable as many as needed and to add others aswell. TestCases.xlsx consist of the following sheets that are all explained in depth on the coming sections:
* Input
* Cases
* PSCAD Compilers

# Input 
<p align="left">
  <img src="https://user-images.githubusercontent.com/122346803/221857770-352acdb2-7b69-48ba-a8fc-e3d14687e6b7.png" width="500" height="40">
</p>

The Input sheet contains model-specific information as seen below. For PowerFactory, only the columns from B-J are important. For PSCAD the columns K-N are also important. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/122346803/213196793-6d4589f7-3f63-4cf7-97da-aa1b309ad7f6.png" width="1200" height="200">
</p>

# Cases
<p align="left">
  <img src="https://user-images.githubusercontent.com/122346803/221857907-a9e9b973-a263-4f9d-a31d-c2801cb18da2.png" width="500" height="40">
</p>

The Cases sheet contains data to setup each case. Rows represent individual cases and the columns specify the setup of each of those cases. More rows can be added to run user-defined cases. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/122346803/213197404-e5e15814-83bf-4412-a1a5-7d227d0da069.png" width="500" height="300">
  <img src="https://user-images.githubusercontent.com/122346803/213197419-0a7934f5-3713-46cd-88fb-4967e2c0ed4b.png" width="600" height="300">
</p>

## Example

As an example, case 30 (Rank, column C) is made to demonstrate the models ability to step reactive power.

> Firstly, the case is active (Included, column D) and will control the reactive power reference signal (QrefCtrl, column I) throughout the case. Active power is initialized to 1 p.u. (P0, column E) with reactive power controlmode, Qmode = 0 (Qmode, column F). In this case Qmode = 0 corresponds to reactive power setpoint control, this is specified in the Input sheet. The reactive power is then initialized to 0 (InitValue, column G). 
>
> Only ´QrefCtrl, column I is activated while column H, M, N and O are deactivated (= 0). Since the case seeks to control the reactive power setpoint, there is no need for simulating a fault, so columns J, K and L are also deactivated (= 0). 
>
> The grid impedance is then scaled to 1 (GridImped, column P) and the total simulation time is set to 145 seconds (Tstop (s), column Q). 

<p align="center">
  <img src="https://user-images.githubusercontent.com/122346803/221859202-22e0834d-6a51-4b4c-966c-3efd3a6f7e6a.png" width="800" height="50">
</p>

> The reactive power setpoint is then controlled throughout the simulation, in this case only in the negative direction. This is done by specifying setpoints in the value sets in column R - AL. 
> * The first point (C1start + C1setpoint + C1ramp, columns R, S and T) starting at the time 3 seconds, drops the reactive power setpoint to -0.1 p.u. with no ramp, i.e. as a step. 
> * Next point (C2start + C2setpoint + C2ramp, columns U, V and W) starts at the time 40 seconds and drops the setpoint to -0.2 p.u. also with no ramp. 
> * Next point (C3start + C3setpoint + C3ramp, columns X, Y and Z) starts at the time 75 seconds and further drops the setpoint to -0.3 p.u. with no ramp.
> * The final point (C4start + C4setpoint + C4ramp, columns AA, AB and AC) starts at 110 seconds, returning the reactive power setpoint to 0 p.u. in a step. Since this is the final point, the setpoint will stay unchanged until end of simulation.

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
