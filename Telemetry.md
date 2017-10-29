### Content:  
  
* #### Overview
* #### Design and Dimensions   
* #### Assembly Instuctions 
* #### Features 

***
 
## Overview ##
Telemetry board is a device used to operate remotely from ground station.Telemetry records and transmits the output of the measured data from the radio module to the instrument.
[deRFmega128-22A02](http://people.inf.ethz.ch/mkovatsc/wiki/_media/general:atmel:derfmega128_22a00.pdf) is the radio module used in the telemetry board.
## Design and Dimensions  ##
![Telemetry board](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/newtelemetry.jpg)
* Board Length – 49.530 mm
* Board Width – 39.370 mm   
**KICAD Files**    
[Telemetry.Pro](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/tele.pro)   
[Telemetry.Sch](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/tele.sch)   
[Telemtry.net](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/telem.net)   
[Telemetry.Kicadpcb](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/telem.kicad_pcb)  
### Assembly Instructions  
![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/tele%20sch.jpg)  
The above figure shows the deRFmega128-22A02 placement, indicating the position and direction placement of radio module on the telemetry board.  
![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/Telemetrynognd.jpg)  
As stated in the deRFmega128-22A02 user Manual , ground plane should not be placed near radio module and the chip antenna.  

### Features

* Compact size: 30 x 22.7 mm 
* Pluggable: 2 male connectors,23 pins per row, 1.27mm pitch
* RF shielding
* Usable signals: power supply, peripheral, programming, debugging, tracing, ADC, GPIO
* Application interfaces: 2xUART, 1xTWI
* Debug/Programming interfaces: 1 x SPI, 1 x JTAG
* Onboard a coaxial receptacle (U.FL) for connecting an external antenna 2.4GHz
* Onboard EEPROM for firmware update over-the-air and/or process data storing.  
  
The features of Radio Modules deRFmega128 that are mentioned above are taken from Dresden Elektronik's  
  
[Online]. Available:[https://www.digikey.de/en/product-highlight/d/dresden-elektronik/radio-modules-derfmega128)   
](https://www.digikey.de/en/product-highlight/d/dresden-elektronik/radio-modules-derfmega128)   

The deRFmega128-22A02 devices are  programmable over JTAG(Joint Test Action Group) interface (TDI, TDO, TCK, TMS). If the JTAG-ICE mkII programmer will be used, no external pull-up resistors are necessary.     
###### JTAG ###
_TCK_ Test clock   
_TDO_ Test Data out   
_TMS_ Test Mode Select   
_NC_ Power Supply to JTAG    
_TDI_ Test data In       
_VCC_ Power Supply 3.3V   
_GND_ used as reference potential    
_nSRST_ System Reset button   
_nTRST_ Test Reset button   
##### UART ###
_GND_ used as reference potential   
_3.3v_ Power supply    
_RXDO_ Receive Data   
_TXDO_ Transmit Data   
_XCKO_ Serial Clock     

