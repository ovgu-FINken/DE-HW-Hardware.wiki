## Contents:
*************************************************
  
* ##### Overview  
* ##### Microcontroller board Design and Kicad Files  
* ##### STM32F446RET6 Microcontroller  
* ##### Interfaces of Microcontroller  
* ##### Component Assembly Instructions  
* ##### List of Components  and their description 
* ##### Programming the Microcontroller Board  
* * *  

### Overview ##  

The Microcontroller processing board is the main unit in which micro controller along with electrical components is placed.This documentation is aimed to provide the basic understanding of the Microcontroller processing board. In this the detailed description of Microcontroller and its interfaces,pins and switches explained.This documentation also provides the list of components we used on MPB and its advantages.
List of components along on the Microcontroller Processing Board:  
* STM32F446RET6
* Polarised capacitor(4.7u)
* Resistors(10k & 2k)Ohms
* Capacitor (100nF)
* WS2812B
* RGB LED´S
* JTAG
* Surface Mount Tactile Switch 
* Pico blade(3Pin)
* Female Right angled Header connections (1 * 3& 1 * 4).
***
### Microcontroller board Design and Kicad Files  
##### KICAD schema    
The entire Schematic design is carried out using the KICAD software.    
The below picture shows how the overall schematic of MPB looks like.   
![MPU Schema ](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/MPU%20Schema.jpg)
The Current microcontroller processing board dimensions   
* Board length = 60.000 mm  
* Board width = 45.000 mm    
**KICAD Files**  
The following are the KICAD files which we have created.   
[Extension Board .Pro](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/extensionBoard.pro)   
[Extension Board .Sch](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/extensionBoard.sch)   
[Extension Board .net](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/extensionBoard.net)   
[Extension Board .Kicadpcb](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/extensionBoard.kicad_pcb)  
### Pin Interfaces on Microcontroller Board  

* #### Front view   
![Printed MPB Front View](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/MPU%20Front%20View.png)    
![Pin functions 1](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/new%20MPU%20interfaces%20frontview.jpg)

* #### Back view   
![Printed MPB Back view](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/MPU%20Back%20View.png)
![Pin functions 2](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/new%20MPU%20interfaces%20backview.jpg)
***
### STM32F446RET6 Microcontroller   

The STM32F446RET6 **[1]**  microcontroller devices are based on the high-performance ARM Cortex-M4 32-bit
which has the operating Frequency 168 MHz (uses the internal clock), Flash 512kB and Ram 128kB.These devices have 64 terminals and support flash programmability, can be surface mounted and uses CMOS technology. The STM32F446RET6 provides required interfaces like I2C, UART, SPI for connecting the devices like sonar sensor, optical flow sensor, IR distance sensor, auto pilot board.
* STM32 is more of a very low power optimized processor, capable of running at very low speeds at low power.
* The STM32 platform provides debugging capability.
* Provides a foundation for building a vast range of embedded systems from simple battery powered dongles to complex real-time systems such as Quad copter autopilots.  
* Supports a real-time operating system. 
***
## Interfaces of Microcontroller   
### I2C ##   
* I2C **[2]** is connected to  Sonar sensor and Optical flow sensor.   
* Out of four I2C bus interfaces two are used that can operate in multi mate and slave modes. These support the standard fast (up to 400 kHz) modes.   
* I2C can support a multi-master system, allowing more than one master to communicate with all devices on the bus.
* Resistors of  2k ohms are connected between SCL, SDA, and 5V. 
* I2C requires a mere two wires but those two wires can support up to 1008 slave devices.
* _Gnd_ (ground) is the reference potential
* _5V_ supplies power to the sensor.
* _SCL_ is the clock line, synchronizing the transaction between the two units.
* _SDA_ is the data line, which is the line carrying the data exchanged between the two units.
![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/I2C1%2CUSART-SPI.jpg)
### USART/UART ##
* The STM32F446RET6 embed four universal synchronous/asynchronous receiver transmitters (USART1, USART2, USART3, and USART6) and two universal asynchronous receiver transmitters (UART4, and UART5).   
* USART1 **[3]** is connected to IR Distance Sensor 
* UART4 is connected to Autopilot board.
* The USART1 is able to communicate at speeds from 5.62 Mbit/s to 11.25 Mbit/s.
* Then UART4 is able to communicate at speeds from 2.81 Mbit/s to 5.62 Mbit/s.
* USART  provides the interface necessary for communication with other serial devices. 
* Synchronous mode requires both data and a clock. 
* Asynchronous mode requires only data. 
* _Gnd_ (ground) is the reference potential
* _3.3V_ supplies power to the sensor.
* _RX_: Receiver   
* _TX_: Transmitter 
### SPI ##
Serial Peripheral Interface Bus (SPI) **[4]** is a synchronous serial communication interface specification used for short distance communication.The devices feature up to four SPIs in slave and master modes in full-duplex and simplex communication modes. SPI1 and SPI4 can communicate at up to 45 Mbits/s, SPI2 and SPI3 can communicate at up to 22.5 Mbit/s. 
 * SPI1 is connected to Ranging Sensor.
* Extremely simple hardware interfacing & software implementation
* Typically lower power requirements, no need of Transceivers
* Signals are unidirectional     
* _GND_ (ground) is the reference potential   
* _3.3V_ supplies power to the sensor.
* _NSS_ Slave Select (often active low, output from master)
* _SCK_ Serial Clock (output from master).
* _MISO_ Master Input Slave Output, or Master In Slave Out (data output from slave)   
* _MOSI_ Master Output Slave Input, or Master Out Slave In (data output from master).
![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/Buttons.jpg)
### ADC ##
Analog-to-digital converters (ADCs) **[5]** there are three 12-bit analog-to-digital converters are embedded and each ADC shares up to 16 external channels, performing conversions in the single-shot or scan mode. In scan mode, automatic conversion is performed on a selected group of analog inputs. Additional logic functions embedded in the ADC interface allow:
* Simultaneous sample and hold
* Interleaved sample and hold.   

The ADC can be served by the DMA controller. An analog watchdog feature allows very precise monitoring of the converted voltage of one, some or all selected channels. An interrupt is generated when the converted voltage is outside the programmed thresholds.
   
![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/11.jpg)
### NRST ##
* NRST **[6]** is the reset pin.Nrst button is pushed to Reset at the end.The only necessary part is a capacitor on the RST line connected to ground that ensures that the line is stable, to prevent unwanted resets of the chip.   
* The NRST pin input driver uses CMOS technology.
* It is connected to a permanent pull-up resistor, RPU
* NRST connection includes a 100nF capacitor to ground.
* The external capacitor on NRST placed as close as possible to the device.
* The reset network protects the device against parasitic resets.
### BOOT ##
BOOT **[7]** pin is for boot loading purpose. It fetches the data source to get instructions. BOOT0 and BOOT1 are connected to VDD via 10K resistor. The boot mode is ON when one of the resistors is connected. In schematic diagram, different resistors are used to choose the logic of the boot pin.   

| BOOT1 | BOOT0 | Boot mode | R1  | R2 | R13 | R14 |   
|----- | ------ |----|----|----|----|-----|
| X 	| 0 |User Flash memory |Open|Closed|Open|closed|
| 0	| 1 |System memory (bootloader) |Closed|Open|Closed|Open|
| 1 	| 1 |Embedded SRAM |Closed|Open|Closed|Open|



### JTAG & SWD ##
A JTAG **[8]** interface is a special interface added to a chip.A test probe need only connect to a single "JTAG port" to have access to all chips on a circuit board.   
* _VCC_ supplies power 3.3v
* _GND_(ground) is the reference potential
* _TDO_ is Test Data Out
* _TCK_ is the Test Clock
* _TMS_ is the Test Mode Select
* _TRST_ is the  Test Reset) optional.   
Serial Wire Debug (SWD) **[9]** provides an easy and risk-free migration from JTAG as the two signals, SWDIO and SWCLK, are overlaid on the TMS and TCK pins, allowing for bi-modal devices that provide the other JTAG signals.   
### Component Assembly Instructions ##  
#### STM32F446RET6 
The following figure gives marking the orientation of microcontroller (indicated with a small circle) for pin 1 identification which is placed in our Printed Circuit Board.   

![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/22.jpg)
![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/33.jpg)
  
#### LED indication  
The direction of SMD green, red LEDs are indicated by polarity marker the marker is at the cathode (-) end.the anode is connected to power supply of 3.3v and 5v respectively.   
 
![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/LED%200805.jpg)   
![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/leds%20assembly.jpg)
#### WS2812 LEDs  
The Led has four pins and the small cut at pin 3 which indicates ground pin and are placed at each corner of the board in the same position.  

![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/WS2812%20new.jpg)

![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/LEDS.jpg)  
  

![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/44.jpg) 
*** 
### List of Components  
   





|Part Number|      Qty     |     Schematic Reference    |                 Description    |                   Use    |
|-----------|--------------|----------------------------|--------------------------------|--------------------------|
| [STM32F446RET6](http://www.mouser.com/ds/2/389/stm32f446mc-956216.pdf) | 1 | U1 | It is a ARM®Cortex®-M4 32-bit  RISC core processor. It supports many advanced communication interfaces such as I2C, SPI, USART, and UART etc.|Due to more interfaces, we decided to choose this microcontroller.| 
| [TPSA475K016R2000](http://datasheet.octopart.com/TPSA475K016R2000-AVX-datasheet-65568172.pdf)| 2 | C6,C11| It is a polarised capacitor having the value of 4.7uF. It has Low ESR series.  CV range: 0.15-1500μF / 2.5-50V.| This capacitor has Low ESR values.|   
| 53261-0371| 1 | P7| It is a 3 pin Picoblade.| The plug-in is fixed i.e. mechanically secured and it cannot be reversed. In order to avoid damage to the components, this Picoblade is used.| 
| FTSH-105-01-L-DV| 1 |  P9   | JTAG is used to provide access to the programming functions.|It is a programmer’s interface.| 
| [B3S-1000P](http://datasheet.octopart.com/B3S-1000P-Omron-datasheet-10854676.pdf)| 2 | SW1,SW2|It is a Surface Mount Tactile Switch for High Density Packaging.| These switch buttons are pressed according to the program and are used to interact with the board.| 
| [1655](http://datasheet.octopart.com/ADA1655-Adafruit-Industries-datasheet-32028139.pdf)| 4 |D5, D6, D7, D8| WS2812B is an intelligent control LED light source that the control circuit and RGB chip are integrated in a package of 5050 components.|LED with low driving voltage, high brightness, scattering angle is large, good consistency, low power and easily programmable.| 
| [598-8120-107F](http://datasheet.octopart.com/598-8120-107F-Dialight-datasheet-547183.pdf)| 2 |D1, D3|It is a surface mount Red LED. It has the maximum forward voltage of 2.6v. | Incorporates latest LED technology, specially designed for surface mounting.| 
| [598-8170-107F](http://datasheet.octopart.com/5988170107F-Dialight-datasheet-8392194.pdf)|2|D2, D4|It is a surface mount micro Green LED . It provides maximum forward voltage of 2.4V.|Uses latest AllnGaP and InGaN technology.| 
| [RC0603FR-0768R1L](http://datasheet.octopart.com/RC0603FR-0768R1L-Yageo-datasheet-118562.pdf)|3|R7, R8, R10| It is a 68.1 Ohms resistor and provides resistance of 3.3V for LED. Maximum working voltage is 50V.| It is used for 3.3V LEDS| 
| [RC0603FR-07150RL](http://datasheet.octopart.com/RC0603FR-07150RL-Yageo-datasheet-8328172.pdf)| 1 |R9| It is a 300 Ohms resistor and provides resistance of 5V to LED. Maximum working voltage is 50V. | High component and equipment reliability. Also, saves PCB space.| 
| RC0603FR-0710KL |4| R1, R2, R11, R12|It is a 10K Ohms resistor.| It provides resistance to tactile switch   | 
| RC0805JR-072KL |4| R3, R4, R5, R6 | It is a 2K Ohms resistor.  |  It provides resistance to sonar and optical flow sensors via I2C interface   | 
| CC0603KRX7R9BB104|12 |C1, C2, C3, C4, C5, C7, C8, C9, C10, C12, C13, C14|It is a 100nF surface mount general purpose ceramic multilayer capacitor. This capacitor tolerates voltage from 6.3v to 50v. It has a capacitance range of 100 pF to 22 µF.| It has high capacitance value.| 
|[PPTC041LGBN-RC](http://datasheet.octopart.com/PPTC041LGBN-RC-Sullins-datasheet-41308905.pdf)| 4| P1, P2, P3, P8| It is a  1*4 female right angle conn header having 3 Amps current rating. These connectors having pin pitch 2.5 mm. Available in straight, right angle and SMT.|These connectors are used for UART and I2C.| 
|[PPTC031LGBN-RC](http://datasheet.octopart.com/PPTC031LGBN-RC-Sullins-datasheet-11567.pdf)|4|P4, P5, P6, P7|It is a 1*3 female right angle conn header with 2.54mm spacing and having 3 Amps current rating.| These connectors are used for ADC, RGB and power.      | 
|[MCP1700T-3002E/TT](http://ww1.microchip.com/downloads/en/DeviceDoc/20001826D.pdf)|1|Voltage Regulator |The voltage regulator is used to convert 5V to 3.3v |The voltage regulator regulates the power and supplies it to Micro controller.       |   

## Programming the board   

Programming is done in CLion using Mbed libraries in C++ language. For using mbed libraries, mbed cli needs to install for exporting into IDE.

Link to software programming:- https://github.com/ovgu-FINken/DE-HW-Software.git

Interface pin names for components which are used in software programming and hardware part are different but the functioning of it is same. In order, to avoid the confusion, the pin names are mentioned below:

|Components| Software| Hardware |
|----------|----------|-----------|
|Sonar sensor|I2C1_SCL|I2C1_SCL|
|Sonar sensor|I2C1_SDA|I2C1_SDA|
|WS2812 LED's|Analogin|RGB_OUT|
|IR sensor|Analogin|ADC1_IN0|

***
# References
**[1]**    
http://www.st.com/content/ccc/resource/technical/document/datasheet/65/cb/75/50/53/d6/48/24/DM00141306.pdf/files/DM00141306.pdf/jcr:content/translations/en.DM00141306.pdf      
**[2]**      
Page-33   
http://www.st.com/content/ccc/resource/technical/document/datasheet/65/cb/75/50/53/d6/48/24/DM00141306.pdf/files/DM00141306.pdf/jcr:content/translations/en.DM00141306.pdf    
https://en.wikipedia.org/wiki/I%C2%B2C    
**[3]**  
Page-34    http://www.st.com/content/ccc/resource/technical/document/datasheet/65/cb/75/50/53/d6/48/24/DM00141306.pdf/files/DM00141306.pdf/jcr:content/translations/en.DM00141306.pdf   
https://en.wikipedia.org/wiki/Universal_synchronous_and_asynchronous_receiver-transmitter     
**[4]**            
Page-34  http://www.st.com/content/ccc/resource/technical/document/datasheet/65/cb/75/50/53/d6/48/24/DM00141306.pdf/files/DM00141306.pdf/jcr:content/translations/en.DM00141306.pdf     
https://en.wikipedia.org/wiki/Serial_Peripheral_Interface_Bus    
**[5]**    
Page-38
http://www.st.com/content/ccc/resource/technical/document/datasheet/65/cb/75/50/53/d6/48/24/DM00141306.pdf/files/DM00141306.pdf/jcr:content/translations/en.DM00141306.pdf    
https://en.wikipedia.org/wiki/Analog-to-digital_converter     
**[6]**    
Page-39,123
http://www.st.com/content/ccc/resource/technical/document/datasheet/65/cb/75/50/53/d6/48/24/DM00141306.pdf/files/DM00141306.pdf/jcr:content/translations/en.DM00141306.pdf     
**[7]**   
Page-22    
http://www.st.com/content/ccc/resource/technical/document/datasheet/65/cb/75/50/53/d6/48/24/DM00141306.pdf/files/DM00141306.pdf/jcr:content/translations/en.DM00141306.pdf     

**[8]**    
Page-39
http://www.st.com/content/ccc/resource/technical/document/datasheet/65/cb/75/50/53/d6/48/24/DM00141306.pdf/files/DM00141306.pdf/jcr:content/translations/en.DM00141306.pdf   
https://en.wikipedia.org/wiki/JTAG    
**[9]**    
**[10]**    