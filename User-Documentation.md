## FINKEN ROBOT 


![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/Finken%20.jpg)



## Design ##
PCB design :A printed circuit board (PCB) mechanically supports and electrically connects electronic components using conductive tracks, pads and other features etched from copper sheets laminated onto a non-conductive substrate. A PCB is a thin board made of fiber glass, composite epoxy or other laminate material. Conductive paths are etched or printed on to board connecting different components on the board such as transistors, resistors and other integrated circuits. It works on the copper films/assembly/circuit that are placed inside of it to provide a pathway for the flow of current. A PCB can hold various electronic components that may be soldered without using visible wires, which facilitates its use.
    
There are three main steps involved in developing the PCB hardware for FINken Robot. They are the following.
* Micro-controller Processing Board
* Power Distribution Board
* Telemetry

## Designing procedure ##   
The following are the designing  procedures involved for the above Phases:-   
  _Schematic Design using KIcad:_ Schematic design is the first phase of the PCB which describes the conceptual design of the project along with the components. It is mainly designed for the general overview of the components and shows the electrical interconnections between them.   
   _BoardLayout Design(PCB):_ A printed circuit board (PCB) mechanically supports and electrically connects electronic components using conductive tracks, lines, pads and other features etched from copper sheets laminated onto a non-conductive substrate. Components (e.g. capacitors, resistors or active devices) are generally soldered on the PCB.   
   _Soldering and Testing of the Hardware:_ Soldering  is a process in which two or more items  are joined together by melting and putting a filler metal (solder) into the joint, the filler metal having a lower melting point than the adjoining metal. Soldering differs from welding in that soldering does not involve melting the work pieces.








***


![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/MPU.jpg)
## Overview ##
The Microcontroller processing board is the main unit in which micro controller along with electrical components are placed.The STM32F446RET6 Micro controller is the main functional unit combined with appropriate capacitors, resistors and some important components.
* STM32 provides a massive set of libraries for each of their processors. 
* STM32 is more of a very low power optimized processor, capable of running at very low speeds at low power.
* The STM32 platform provide debugging capability .
* Provides a foundation for building a vast range of embedded systems from simple battery powered dongles to complex real-time systems such as Quad copter autopilots.
* This component family includes dozens of distinct con- figurations providing wide-ranging choices in memory sizes, available peripherals, performance, and power.    
* Supports a real-time operating system.   
The components and connections that are placed on the board are the following:-   
1. STM32F446RET6
1. Polarised capacitor(4.7u)
1. Resistors(10k & 2k)Ohms
1. Capacitor (100nF)
1. WS2812B
1. RGB LED´S
1. JTAG
1. Surface Mount Tactile Switch 
1. Pico blade(3Pin)
1. Female Right angled Header connections (1 * 3& 1 * 4).
## Design and Dimensions
### KICAD schema  ##
![MPU Schema ](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/MPU%20Schema.jpg)
The Current microcontroller processing board dimensions   
* Board length = 60.000 mm  
* Board width = 45.000 mm    
**KICAD Files**  
[Extension Board .Pro](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/extensionBoard.pro)   
[Extension Board .Sch](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/extensionBoard.sch)   
[Extension Board .net](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/extensionBoard.net)   
[Extension Board .Kicadpcb](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/extensionBoard.kicad_pcb)  
### Printed Board 
####  Front View ##
![Printed MPB Front View](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/MPU%20Front%20View.png) 
#### Back View ##
![Printed MPB Back view](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/MPU%20Back%20View.png)

#### PIN Interfaces ## 
![Pin functions 1](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/new%20MPU%20interfaces%20frontview.jpg)

![Pin functions 2](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/new%20MPU%20interfaces%20backview.jpg)



## Interfaces of Microcontroller
The STM32F446RET6 microcontroller  devices are based on the high-performance ARM Cortex-M4 32-bit
which has the operating Frequency 168 MHz (uses internal clock) and Flash 512kB  & Ram 128kB.These devices have 64 terminals and support flash programability, can be surface mounted and uses CMOS technology. The STM32F446RET6 provides required interfaces like I2C, UART, SPI for connecting the devices like sonar sensor, optical flow sensor, IR distance sensor, auto pilot board.

### I2C ##   
* I2C is connected to  Sonar sensor and Optical flow sensor.   
* Out of four I2C bus interfaces two are used that can operate in multiMate and slave modes. These support the standard (up to 100 KHz) and fast (up to 400 KHz) modes.   
* It is an open-drain/open-collector communication standard which implies integrated circuits (IC’s) with different voltage supply rails can be connected for communication. 
* I2C can support a multi-master system, allowing more than one master to communicate with all devices on the bus.
* Resistors of  2k ohms are connected between SCL,SDA and 5V. 
* It can be fairly trivially implemented in software.   
* I2C requires a mere two wires but those two wires can support up to 1008 slave devices.
* _Gnd_ (ground) is the reference potential
* _5V_ supplies power to the sensor.
* _SCL_ is the clock line, synchronizing the transaction between the two units.
* _SDA_ is the data line, which is the line carrying the data exchanged between the two units.
### USART/UART ##
* The STM32F446RET6 embed four universal synchronous/asynchronous receiver transmitters (USART1, USART2, USART3 and USART6) and two universal asynchronous receiver transmitters (UART4, and UART5).   
* USART1 is connected to IR Distance Sensor 
* UART4 is connected to Autopilot board.
* The USART1 is able to communicate at speeds from 5.62 Mbit/s to 11.25 Mbit/s.
* Then UART4 is able to communicate at speeds from 2.81 Mbit/s to 5.62 Mbit/s.
* USART provides the interface necessary for communication with other serial devices. 
* Synchronous mode requires both data and a clock. 
* Asynchronous mode requires only data. 
* _Gnd_ (ground) is the reference potential
* _3.3V_ supplies power to the sensor.
* _RX(Receiver)_:All operations of the UART hardware are controlled by a clock signal which runs at a multiple of the data rate,typically 8 times the bit rate. The receiver tests the state of the incoming signal on each clock pulse, looking for the beginning of the start bit. If the apparent start bit lasts at least one-half of the bit time, it is valid and signals the start of a new character.
* _TX(Transmitter)_:Transmission operation is simpler as the timing does not have to be determined from the line state, nor is it bound to any fixed timing intervals. As soon as the sending system deposits a character in the shift register (after completion of the previous character), the UART generates a start bit, shifts the required number of data bits out to the line, generates and sends the parity bit (if used), and sends the stop bits.   
### SPI ##
Serial Peripheral Interface bus (SPI) is a synchronous serial communication interface specification used for short distance communication.The devices feature up to four SPIs in slave and master modes in full-duplex and simplex communication modes. SPI1, and SPI4 can communicate at up to 45 Mbits/s, SPI2 and SPI3 can communicate at up to 22.5 Mbit/s. 
 * SPI1 is connected to Ranging Sensor.
* Arbitrary choice of message size, content, and purpose
* Extremely simple hardware interfacing & software implementation
* Typically lower power requirements, no need of Transceivers
* Signals are unidirectional     
* _GND_ (ground) is the reference potential   
* _3.3V_ supplies power to the sensor.
* _NSS_ Slave Select (often active low, output from master)
* _SCK_ Serial Clock (output from master).
* _MISO_ Master Input Slave Output, or Master In Slave Out (data output from slave)   
* _MOSI_ Master Output Slave Input, or Master Out Slave In (data output from master).
### NRST ##
* NRST is the reset pin
* The NRST pin input driver uses CMOS technology.
* It is connected to a permanent pull-up resistor, RPU
* NRST connection includes a 100nF capacitor to ground.
* The external capacitor on NRST placed as close as possible to the device.
* The reset network protects the device against parasitic resets.
* It's an Input and Output: it pulls low externally on all system resets
### BOOT ##
BOOT pin is  for boot loading purpose. It is used to flash the main memory and system memory.
 BOOT0 and BOOT1 are connected to VDD via 10K resistor in order to never leave them floating. 
In order to be high via jumper BOOT0 and BOOT1 are connected to ground via 10K resistors.
Pins BOOT0 and BOOT1 select how the STM32 starts.   

| BOOT1 | BOOT0 | Boot mode |   
|-----|------|----|
| X 	| 0 |User Flash memory |
| 0	| 1 |System memory (bootloader) |
| 1 	| 1 |Embedded SRAM |

### JTAG & SWD ##
A JTAG interface is a special interface added to a chip. Depending on the version of JTAG, two, four, or five pins are added. The four and five pin interfaces are designed so that multiple chips on a board can have their JTAG lines daisy-chained together if specific conditions are met.The two pin interface is designed so that multiple chips can be connected in a star topology. In either case a test probe need only connect to a single "JTAG port" to have access to all chips on a circuit board.
* _VCC_ supplies power 3.3v
* _GND_(ground) is the reference potential
* _TDO_ is Test Data Out
* _TCK_ is the Test Clock
* _TMS_ is the Test Mode Select
* _TRST_ is the  Test Reset) optional.   

Nrst button is pushed to Reset at the end.The only necessary part is a capacitor on the RST line connected to ground that ensures that the line is stable, to prevent unwanted resets of the chip.   
Serial Wire Debug (SWD)provides an easy and risk free migration from JTAG as the two signals, SWDIO and SWCLK, are overlaid on the TMS and TCK pins, allowing for bi-modal devices that provide the other JTAG signals.   
### ADC ##
Analog-to-digital converters (ADCs)there are three 12-bit analog-to-digital converters are embedded and each ADC shares up to 16 external channels, performing conversions in the single-shot or scan mode. In scan mode, automatic conversion is performed on a selected group of analog inputs. Additional logic functions embedded in the ADC interface allow:
* Simultaneous sample and hold
* Interleaved sample and hold.   

The ADC can be served by the DMA controller. An analog watchdog feature allows very precise monitoring of the converted voltage of one, some or all selected channels. An interrupt is generated when the converted voltage is outside the programmed thresholds.
### List of Components ##

|Part Number|      Qty     |     Schematic Reference    |                 Description    |                   Use    |
|-----------|--------------|----------------------------|--------------------------------|--------------------------|
| [STM32F446RET6](http://www.mouser.com/ds/2/389/stm32f446mc-956216.pdf) | 1 | U1 | It is a ARM®Cortex®-M4 32-bit  RISC core processor. It supports many advanced communication interfaces such as I2C, SPI, USART and UART etc.|Due to more interfaces, we decided to choose this microcontroller.| 
| [TPSA475K016R2000](http://datasheet.octopart.com/TPSA475K016R2000-AVX-datasheet-65568172.pdf)| 2 | C6| It is a polarised capacitor having the value of 4.7uF. It has Low ESR series.  CV range: 0.15-1500μF / 2.5-50V.| This capacitor has Low ESR values.|   
| 53261-0371| 1 | P7| It is a 3 pin Picoblade.| The plug-in is fixed i.e. mechanically secured and it cannot be reversed. In order to avoid damage to the components, this Picoblade is used.| 
| FTSH-105-01-L-DV| 1 |  P9   | JTAG is used to provide access to the programming functions.|It is a programmer’s interface.| 
| [B3S-1000P](http://datasheet.octopart.com/B3S-1000P-Omron-datasheet-10854676.pdf)| 2 | SW1,SW2|It is a Surface Mount Tactile Switch for High Density Packaging.| These switch buttons are pressed according to the program and are used to interact with the board.| 
| [1655](http://datasheet.octopart.com/ADA1655-Adafruit-Industries-datasheet-32028139.pdf)| 4 |D5, D6, D7, D8| WS2812B is a intelligent control LED light source that the control circuit and RGB chip are integrated in a package of 5050 components.|LED with low driving voltage, high brightness, scattering angle is large, good consistency, low power and easily programmable.| 
| [598-8120-107F](http://datasheet.octopart.com/598-8120-107F-Dialight-datasheet-547183.pdf)| 2 |D1, D3|It is a surface mount Red LED. It has maximum forward voltage of 2.6v. | Incorporates latest LED technology, specially designed for surface mounting.| 
| [598-8170-107F](http://datasheet.octopart.com/5988170107F-Dialight-datasheet-8392194.pdf)|2|D2, D4|It is a surface mount micro Green LED . It provides maximum forward voltage of 2.4V.|Uses latest AllnGaP and INGaN technology.| 
| [RC0603FR-0768R1L](http://datasheet.octopart.com/RC0603FR-0768R1L-Yageo-datasheet-118562.pdf)|3|R7, R8, R10| It is an 68.1 Ohms resistor and provides resistance of 3.3V for LED. Maximum working voltage is 50V.| It is used for 3.3V LEDS| 
| [RC0603FR-07150RL](http://datasheet.octopart.com/RC0603FR-07150RL-Yageo-datasheet-8328172.pdf)| 1 |R9| It is a 150 Ohms resistor and provides resistance of 5V to LED. Maximum working voltage is 50V. | High component and equipment reliability. Also saves pcb space.| 
| RC0603FR-0710KL |4| R1, R2, R11, R12|It is a 10K Ohms resistor.| It provides resistance to tactile switch   | 
| RC0805JR-072KL |4| R3, R4, R5, R6 | It is a 2K Ohms resistor.  |  It provides resistance to sonar and optical flow sensors via I2C interface   | 
| CC0603KRX7R9BB104|12 |C1, C2, C3, C4, C5, C7, C8, C9, C10, C12, C13, C14|It is a 100nF surface mount general purpose ceramic multilayer capacitor. This capacitor tolerates voltage from 6.3v to 50v. It has a capacitance range of 100 pF to 22 µF.| It has high capacitance value.| 
|[PPTC041LGBN-RC](http://datasheet.octopart.com/PPTC041LGBN-RC-Sullins-datasheet-41308905.pdf)| 4| P1, P2, P3, P8| It is a  1*4 female right angle conn header having 3 Amps current rating. This connectors having pin pitch 2.5 mm. Available in straight, right angle and SMT.|These connectors are used for UART and I2C.| 
|[PPTC031LGBN-RC](http://datasheet.octopart.com/PPTC031LGBN-RC-Sullins-datasheet-11567.pdf)|4|P4, P5, P6, P7|It is a 1*3 female right angle conn header with 2.54mm spacing and having 3 Amps current rating.| These connectors are used for ADC, RGB and power.      | 
|[MCP1700T-3002E/TT](http://ww1.microchip.com/downloads/en/DeviceDoc/20001826D.pdf)|1|Voltage Regulator |The voltage regulator is used to convert 5V to 3.3v |The voltage regulator regulates the power and supplies it to Micro controller .       |   





#PDB







## Overview ##
* This section is power supply for whole copter which is powered by the 12V battery. 
* First External battery supply power for Power distribution board.
* The 12V is then converted into 5V and 3.3V using the regulators.
* The board then powers Microcontroller processing board,Telemetry board and Motors.
* The board is designed with six ports.
* The board is designed in a way such that each connecting port has all the four important connections such that any of the boards can be connected to one of the port.   

### Design and Dimensions  #

![Power Distribution Board ](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/PDB.png)
![ PDB layout ](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/new%20PDB%20layout%20.jpg)  
* Board Length - 50.800mm
* Board Width - 30.400mm   
**KICAD Files**   
[PDB.Pro](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/PGP.pro)   
[PDB.Sch](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/PGP.sch)   
[PDB.net](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/PGP.net)   
[PDB.Kicadpcb](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/PDB%20NEW.kicad_pcb)  

### The four important power connections are:   

_GND_ used as the reference potential

_3V_ used for autopilot,ranging sensor,IR distance sensor and also JTAG ,BOOT configuration.

_5V_ used for sonar sensor and Optical flow sensor and powers RGB Leds

_12V_ direct power supply from battery   


## List of Components ##

|Sl.No.| Part Number | Qty | Schematic Reference | Description | Use|
|-------|-------|-------|-------|-------|-------|
|1| [D24V10F3](https://www.pololu.com/product/2830)|1|P2|D24V10F3 is a pololu 3.3v, 1 Amp step down voltage regulator. This regulator offers typical efficiencies between 80% and 90% and has a very low dropout, so it can be used with input voltages as low as a few hundred millivolts above 3.3 V. |The compact(0.5″ × 0.7″)  D24V10F3 synchronous buck voltage regulator takes an input voltage of up to 36 V and efficiently reduces it to 3.3 V while allowing for a maximum output current of 1 A.|
|2| [D24V10F5](https://www.pololu.com/product/2831)|1|P1|D24V10F5 is a pololu 5v, 1 Amp step down voltage regulator. This regulator offers typical efficiencies between 85% and 90% and has a very low dropout, so it can be used with input voltages as low as a few hundred millivolts above 5 V.|The compact (0.5″ × 0.7″) D24V10F5 synchronous buck voltage regulator takes an input voltage of up to 36 V and efficiently reduces it to 5 V while allowing for a maximum output current of 1 A.|



#Telemetry



## Overview ##
A telemetry board is a device used to remotely measure any quantity. It consists of a sensor, a transmission path, and a display, recording, or control device. Telemeters are the physical devices used in telemetry. Electronic devices are widely used in telemetry and can be wireless and analog or digital.
[deRFmega128-22A02](http://people.inf.ethz.ch/mkovatsc/wiki/_media/general:atmel:derfmega128_22a00.pdf) is the radio module used in the telemetry board.
## Design and Dimensions  ##
![Telemetry board](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/Telemetry.png)
* Board Length – 49.530 mm
* Board Width – 39.370 mm   
**KICAD Files**    
[Telemetry.Pro](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/tele.pro)   
[Telemetry.Sch](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/tele.sch)   
[Telemtry.net](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/telem.net)   
[Telemetry.Kicadpcb](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/telem.kicad_pcb)  
### Features

* Compact size: 30 x 22.7 mm 
* Pluggable: 2 male connectors,23 pins per row, 1.27mm pitch
* RF shielding
* Usable signals: power supply, peripheral, programming, debugging, tracing, ADC,GPIO
* Application interfaces: 2xUART, 1xTWI
* Debug/Programming interfaces: 1 x SPI, 1 x JTAG
* Onboard a coaxial receptacle (U.FL) for connecting an external antenna 2.4GHz
* Onboard EEPROM for firmware update over-the-air and/or process data storing.   

The deRFmega128-22A02 devices are  programmable over JTAG(Joint Test Action Group) interface (TDI, TDO, TCK, TMS). If the JTAG-ICE mkII programmer will be used, no external pull-up resistors are necessary.   

   
 ### JTAG ###
_TCK_ Test clock   
_TDO_ Test Data out   
_TMS_ Test Mode Select   
_NC_ Power Supply to JTAG    
_TDI_ Test data In       
_VCC_ Power Supply 3.3V   
_GND_ used as reference potential    
_nSRST_ System Reset button   
_nTRST_ Test Reset button
  ### UART ###
_GND_ used as reference potential   
_3.3v_ Power supply    
_RXDO_ Receive Data   
_TXDO_ Transmit Data   
_XCKO_ Serial Clock     

