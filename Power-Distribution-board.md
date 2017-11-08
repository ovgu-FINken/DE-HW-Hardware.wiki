## Power Distribution Board  

***

### Content:  
  
* #### Overview
* #### Design and Dimensions  
* #### Assembly Instructions   
* #### Power connections  
* #### List of Components  

***
## Overview ##
* This section is the power supply for the whole copter which is powered by the 12V battery. 
* First External battery supply power for Power distribution board.
* The 12V is then converted into 5V and 3.3V using the regulators.
* The board then powers Microcontroller processing board, Telemetry board and Motors.
* The board is designed with six ports.
* The board is designed in a way such that each connecting port has all the four important connections such that any of the boards can be connected to one of the port.   
***
### Design and Dimensions  #

![Power Distribution Board ](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/PDB.png)  
* Board Length - 50.800mm
* Board Width - 30.400mm   
**KICAD Files**   
[PDB.Pro](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/PGP.pro)   
[PDB.Sch](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/PGP.sch)   
[PDB.net](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/PGP.net)   
[PDB.Kicadpcb](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/PDB%20NEW.kicad_pcb)  

The footprints of two Pololu step-down voltage regulators (3.3v, 5v) is unavailable in Kicad footprint library. So we designed the voltage regulator footprint with 5 pins (PG, SHDN, VIN, GND, VOUT) in which only three pins (VIN, GND, VOUT) are required for our application.
In Power distribution Board, the footprints of the voltage regulator are placed on the bottom (3.3v)and top side (5V) of the board.
***
### Assembly Instructions  
The footprint of the Pololu Voltage regulators that we designed are placed in the reverse direction (i.e., Vout, GND, Vin) for the 3.3V voltage regulator.This design consideration has opted in order to avoid the complexity of connections that effects other footprints.Since both 3.3V and 5V voltage regulators have the same footprints(Except the pin placement direction)we placed 5V regulator at 3.3V regulator footprint and vice-versa.
 
![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/PDBSFB.png)  
   
### Front view  

![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/3.3V%20VR.jpg)  
![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/pdbb3%2C3v.jpg)  
  
   
![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/3.3V%20pcb.jpg)   
   
### Back view  
  
![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/5V%20VR.png)  
![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/pdbback.jpg)   
  
![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/5v%20on%20pcb.png)  
 

### Power Connections  
   

_GND_ used as the reference potential.

_3V_ used for autopilot, ranging sensor, JTAG, BOOT configuration and microcontroller.

_5V_ used for sonar sensor and powers RGB LEDs.

_12V_ direct power supply from the battery and also used for motors and IR distance sensor.

***
## List of Components ##

|Sl.No.| Part Number | Qty | Schematic Reference | Description | Use|
|-------|-------|-------|-------|-------|-------|
|1| [D24V10F3](https://www.pololu.com/product/2830)|1|P2|D24V10F3 is a Pololu 3.3v, 1 Amp step down voltage regulator. This regulator offers typical efficiencies between 80% and 90% and has a very low dropout, so it can be used with input voltages as low as a few hundred millivolts above 3.3 V. |The compact(0.5″ × 0.7″)  D24V10F3 synchronous buck voltage regulator takes an input voltage of up to 36 V and efficiently reduces it to 3.3 V while allowing for a maximum output current of 1 A.|
|2| [D24V10F5](https://www.pololu.com/product/2831)|1|P1|D24V10F5 is a Pololu 5v, 1 Amp step down voltage regulator. This regulator offers typical efficiencies between 85% and 90% and has a very low dropout, so it can be used with input voltages as low as a few hundred millivolts above 5 V.|The compact (0.5″ × 0.7″) D24V10F5 synchronous buck voltage regulator takes an input voltage of up to 36 V and efficiently reduces it to 5 V while allowing for a maximum output current of 1 A.
***
