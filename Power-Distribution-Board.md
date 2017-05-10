## Overview ##
* This section is power supply for whole copter which is powered by the 12V battery. 
* First External battery supply power for Power distribution board.
* The 12v is then converted into 5V and 3.3V using the regulators.
* The board then powers Microcontroller processing board,Telemetry board and Motors.
* The board is designed with six ports.
* The board is designed in a way such that each connecting port has all the four important connections such that any of the boards can be connected to one of the port.   

The four important power connections are:   

_GND_ used as the reference potential

_3V_ used for autopilot,ranging sensor,IR distance sensor and also JTAG ,BOOT configuration.

_5V_ used for sonar sensor and Optical flow sensor and powers RGB Leds

_12_ direct power supply from battery   


# Design #

## Power Distribution Board Layouts ##

![Power Distribution Board ](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/PDB.png)

![ PDB layout ](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/PDB%20layout1.jpg)

## List of Components ##

|Sl.No.| Part Number | Qty | Schematic Reference | Description | Use|
|-------|-------|-------|-------|-------|-------|
|1| [D24V10F3](https://www.pololu.com/product/2830)|1|P2|D24V10F3 is a pololu 3.3v, 1 Amp step down voltage regulator. This regulator offers typical efficiencies between 80% and 90% and has a very low dropout, so it can be used with input voltages as low as a few hundred millivolts above 3.3 V. |The compact(0.5″ × 0.7″)  D24V10F3 synchronous buck voltage regulator takes an input voltage of up to 36 V and efficiently reduces it to 3.3 V while allowing for a maximum output current of 1 A.|
|2| [D24V10F5](https://www.pololu.com/product/2831)|1|P1|D24V10F5 is a pololu 5v, 1 Amp step down voltage regulator. This regulator offers typical efficiencies between 85% and 90% and has a very low dropout, so it can be used with input voltages as low as a few hundred millivolts above 5 V. They are switching regulators.|The compact (0.5″ × 0.7″) D24V10F5 synchronous buck voltage regulator takes an input voltage of up to 36 V and efficiently reduces it to 5 V while allowing for a maximum output current of 1 A.|
 
