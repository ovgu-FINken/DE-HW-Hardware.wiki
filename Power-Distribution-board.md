## Power Distribution Board  

***

### Content:  
  
### Overview
### Design and Dimensions  
### Assembly Instructions  
  
### Power connections  
### List of Components  

***







## Overview ##
* This section is power supply for whole copter which is powered by the 12V battery. 
* First External battery supply power for Power distribution board.
* The 12V is then converted into 5V and 3.3V using the regulators.
* The board then powers Microcontroller processing board,Telemetry board and Motors.
* The board is designed with six ports.
* The board is designed in a way such that each connecting port has all the four important connections such that any of the boards can be connected to one of the port.   

### Design and Dimensions  #

![Power Distribution Board ](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/PDB.png)  
* Board Length - 50.800mm
* Board Width - 30.400mm   
**KICAD Files**   
[PDB.Pro](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/PGP.pro)   
[PDB.Sch](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/PGP.sch)   
[PDB.net](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/PGP.net)   
[PDB.Kicadpcb](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/PDB%20NEW.kicad_pcb)  
### Assembly Instrutions  
In Power Distribution Board, we used pololu voltage regulators for 3.3V,5V respectively. In Kicad application, the Pololu Voltage regulators component foot print with 3pins (Vin,Gnd,Vout) is created by our team .The pins are placed in the other way (i.e., Vout,Gnd,Vin) for 3.3V voltage regulator and is complex to connect on the board as it affects the connection of other foot prints (i.e., Battery connecting pin). So, we placed 5V regulator at 3.3V regulator footprint and 3.3V regulator at 5V regulator foot print and the above placement works as per our requirement.   

![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/3.3V%20VR.jpg)  
![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/5V%20VR.png)  
![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/5v%20on%20pcb.png)  
 

### power connections  
   

_GND_ used as the reference potential

_3V_ used for autopilot,ranging sensor,IR distance sensor and also JTAG ,BOOT configuration.

_5V_ used for sonar sensor and Optical flow sensor and powers RGB Leds

_12V_ direct power supply from battery   


## List of Components ##

|Sl.No.| Part Number | Qty | Schematic Reference | Description | Use|
|-------|-------|-------|-------|-------|-------|
|1| [D24V10F3](https://www.pololu.com/product/2830)|1|P2|D24V10F3 is a pololu 3.3v, 1 Amp step down voltage regulator. This regulator offers typical efficiencies between 80% and 90% and has a very low dropout, so it can be used with input voltages as low as a few hundred millivolts above 3.3 V. |The compact(0.5″ × 0.7″)  D24V10F3 synchronous buck voltage regulator takes an input voltage of up to 36 V and efficiently reduces it to 3.3 V while allowing for a maximum output current of 1 A.|
|2| [D24V10F5](https://www.pololu.com/product/2831)|1|P1|D24V10F5 is a pololu 5v, 1 Amp step down voltage regulator. This regulator offers typical efficiencies between 85% and 90% and has a very low dropout, so it can be used with input voltages as low as a few hundred millivolts above 5 V.|The compact (0.5″ × 0.7″) D24V10F5 synchronous buck voltage regulator takes an input voltage of up to 36 V and efficiently reduces it to 5 V while allowing for a maximum output current of 1 A.
***
