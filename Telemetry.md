### Content:  
  
* #### Overview
* #### Design and Dimensions   
* #### Assembly Instuctions 
* #### Technical Specifications  
* #### References

***
 
## Overview ##
Telemetry[1] board is a device used to operate remotely from ground station.Telemetry records and transmits the output of the measured data from the radio module to the instrument.
[deRFmega128-22A02](http://people.inf.ethz.ch/mkovatsc/wiki/_media/general:atmel:derfmega128_22a00.pdf) is the radio module used in the telemetry board.
***
## Design and Dimensions  ##
![Telemetry board](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/newtelemetry.jpg)
* Board Length – 49.530 mm
* Board Width – 39.370 mm   
**KICAD Files**    
[Telemetry.Pro](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/tele.pro)   
[Telemetry.Sch](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/tele.sch)   
[Telemtry.net](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/telem.net)   
[Telemetry.Kicadpcb](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/telem.kicad_pcb)  
***
### Assembly Instructions   
   
![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/TELES.png)  

![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/tele%20sch.jpg)  
The above figure shows the deRFmega128-22A02 placement, indicating the position and direction placement of radio module on the telemetry board.  
![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/Telemetrynognd.jpg)  
![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/TELENG.png)  
  
As stated in the deRFmega128-22A02 user Manual, ground plane should not be placed near radio module and the chip antenna [2].  
***      
### Technical Specifications 
The technical specification which we use for the radio module is taken from the datasheet of [deRFmega128-22A02](http://people.inf.ethz.ch/mkovatsc/wiki/_media/general:atmel:derfmega128_22a00.pdf)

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
### References  
**[1]** "telemetry" http://www.dictionary.com/browse/telemetry>. 
  
**[2]** https://www.yumpu.com/en/document/view/8226944/user-manual-radio-modules-derfmega128-22a00-22a02-22c00

