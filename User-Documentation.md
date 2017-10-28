## Overview 
FINken robots are  the newest generation of  copters with more power, better communication and more sensors.   
Specifications:   
* Optical flow sensor with sonar ranging towards ground   
* Infrared distance sensor towards ground   
* sonar ranging sensor   
* Power distribution board for power supply to the whole copter   
* Telemetry board for communication   
## Design ##
_PCB design_ :A printed circuit board (PCB) mechanically supports and electrically connects electronic components. It is made of fiber glass or other laminate material. PCB works on  copper films, assembly, circuit that provide way to connect different electric components.  
  _Schematic Design using KIcad_ :Schematic design describes the conceptual design of the project. It is the first phase of Design.The schematic also includes footprints of various components that are to be placed.This schematic design is performed in order to gain the general overview of components and interconnection among the electrical components.   
 _Assembly_ : An assembly is a manufacturing process in which parts (usually interchangeable parts) are added to the board  until the final product is produced.    
_Soldering_ : Soldering is the process in which two or more items are joined together.This joining is performed either by melting and putting a filler metal (solder) into the joint. In this project various components  like Resistors, capacitors,pins, switches.. etc are soldered on the PCB boards. 
Three separate boards are designed because of design considerations and flexibility.They are the following.
* [Microcontroller Processing Board](https://github.com/ovgu-FINken/DE-HW-Hardware/wiki/Microcontroller-Processing-Board)
* [Power Distribution board](https://github.com/ovgu-FINken/DE-HW-Hardware/wiki/Power-Distribution-board)
* [Telemetry](https://github.com/ovgu-FINken/DE-HW-Hardware/wiki/Telemetry)
#### Microcontroller Processing Board
The Microcontroller processing board is the main unit in which micro controller along with electrical components is placed.The STM32F446RET6 Micro controller is the main functional unit combined with appropriate capacitors, resistors, and some important components.
#### Power Distribution board
The Power distribution board supplies power to the whole copter.The External power is supplied using the batteries.The 12V is converted to  5V and 3.3V using the voltage regulators.The board then powers Microcontroller processing board,Telemetry board and Motors.The board is designed with six ports.The board is designed in a way such that each connecting port has all the four important connections such that any of the boards can be connected to one of the port.
#### Telemetry        
A telemetry board is a device used to remotely measure any quantity. It consists of a sensor, a transmission path, and a display, recording, or control device. Telemeters are the physical devices used in telemetry. Electronic devices are widely used in telemetry and can be wireless and analog or digital. deRFmega128-22A02 is the radio module used in the telemetry board.







