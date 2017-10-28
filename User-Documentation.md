## Overview 
FINken robots are  the newest generation of  copters with more power, better communication and more sensors.   
Specifications:   
* Optical flow sensor with sonar ranging towards ground   
* Infrared distance sensor towards ground   
* sonar ranging sensor   
* Power distribution board for power supply to the whole copter   
* Telemetry board for communication   
## Design ##
PCB design :A printed circuit board (PCB) mechanically supports and electrically connects electronic components using conductive tracks, pads and other features etched from copper sheets laminated onto a non-conductive substrate. A PCB is a thin board made of fiber glass, composite epoxy or other laminate material. Conductive paths are etched or printed on to board connecting different components on the board such as transistors, resistors and other integrated circuits. It works on the copper films/assembly/circuit that are placed inside of it to provide a pathway for the flow of current. A PCB can hold various electronic components that may be soldered without using visible wires, which facilitates its use.
    
### Designing procedure ##    
  _Schematic Design using KIcad:_ Schematic design is the first phase of the PCB which describes the conceptual design of the project along with the components. It is mainly designed for the general overview of the components and shows the electrical interconnections between them.   
 _Assembly:_ An assembly is a manufacturing process in which parts (usually interchangeable parts) are added to the board  until the final product is produced.
_Soldering_  is a process in which two or more items  are joined together by melting and putting a filler metal (solder) into the joint, the filler metal having a lower melting point than the adjoining metal. Soldering differs from welding in that soldering does not involve melting the work pieces.Components (e.g. capacitors, resistors or active devices) are soldered on the PCB.   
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







