## Overview ##
The Microcontroller processing board is the main unit in which micro controller along with electrical components are placed.The STM32F44RET6 Micro controller is the main functional unit combined with appropriate Capacitors and Resistors and some important components.The components and connections that are placed on the board are the following.
1. STM32F44RET6
1. Polarised capacitor(4.7u)
1. Pico blade(3Pin)
1. JTAG
1. Surface Mount Tactile Switch 
1. WS2812B(RGB LED's)
1. LED
1. Resistors(3.3V&5V)
1. Resistors(10k & 2k)Ohms
1. Capacitor (100nF)
1. Female Right angled Header connections (1 * 3& 1 * 4).


The STM32F446RET6 devices are based on the high-performance ARM® Cortex®-M4 32-bit RISC core operating at a frequency of up to 180 MHz. The Cortex-M4 core features a Floating point unit (FPU) single precision which supports all ARM® single-precision data-processing instructions and data types. It also implements a full set of DSP instructions and a memory protection unit (MPU) which enhances application security.   
They also feature standard and advanced communication interfaces.
1) Four I2Cs
2) Four SPIs,
3) Three I2Ss full simplex. 
4) Four USARTs plus two UARTs
5) An USB OTG full-speed and an USB OTG high-speed with full-speed capability 
6) Two CANs
7) Two SAIs serial audio interfaces. To achieve audio class accuracy.
8) An SDIO/MMC interface
9) Camera interface
10) HDMI-CEC
11) SPDIF Receiver 
12) QuadSPI   

   The STM32F446RET6 devices operates in the –40 to +105 °C temperature range from a 1.7 to 3.6 V power supply.The devices offer devices in 6 packages ranging from 64 pins to 144 pins. The set of included peripherals changes with the device chosen.
## Design & Description ##

![Schematic of Micro-Controller Processing Board](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/Microcontroller%20Processing%20board-page-001%20(1).jpg)

The List of STM32F446RET6 Pins used are the following 
1. I2C 
1. UART
1. SPI
1. NRST
1. BOOT
1. VCAP
1. ADC
1. SWD
1. VDD

## I2C ##   
Two I2C bus interfaces are used that can opearte in multimaster and slave modes.These support the standard(up to 100KHz ) and fast (up to 400 KHz)modes.   
I2C1: It is used for Sonar sensor   
FI2C1:It is used for optical flow sensor   
* _Gnd_ (ground) is the reference potential
* _5V_ supplies power to the sensor.
* _SCL_ is the clock line, synchronizing the transaction between the two units.
* _SDA_ is the data line, which is the line carrying the data exchanged between the two units.
* Along the Path line Resistors of  2k ohms and voltage of 5V are connceted.   
## UART ##
The devices embed four universal synchronous/asynchronous receiver transmitters (USART1, USART2, USART3 and USART6) and four universal asynchronous receiver transmitters (UART4, and UART5).   
UART1: It is connected to IR Distance Sensor    
UART4: It is connected to Auto pilot board
* _Gnd_ (ground) is the reference potential
* _3.3V_ supplies power to the sensor.
* _RX(Receiver)_:All operations of the UART hardware are controlled by a clock signal which runs at a multiple of the data rate,typically 8 times the bit rate. The receiver tests the state of the incoming signal on each clock pulse, looking for the beginning of the start bit. If the apparent start bit lasts at least one-half of the bit time, it is valid and signals the start of a new character.
* _TX(Transmitter)_:Transmission operation is simpler as the timing does not have to be determined from the line state, nor is it bound to any fixed timing intervals. As soon as the sending system deposits a character in the shift register (after completion of the previous character), the UART generates a start bit, shifts the required number of data bits out to the line, generates and sends the parity bit (if used), and sends the stop bits.   
## SPI ##
The Serial Peripheral Interface bus (SPI) is a synchronous serial communication interface specification used for short distance communication.The devices feature up to four SPIs in slave and master modes in full-duplex and simplex communication modes. SPI1, and SPI4 can communicate at up to 45 Mbits/s, SPI2 and SPI3 can communicate at up to 22.5 Mbit/s.   
SPI1:It is used for the ranging sensor.   
* _GND_ (ground) is the reference potential   
* _3.3V_ supplies power to the sensor.
* _NSS_ Slave Select (often active low, output from master)
* _SCK_ Serial Clock (output from master).
* _MISO_ Master Input Slave Output, or Master In Slave Out (data output from slave)   
* _MOSI_ Master Output Slave Input, or Master Out Slave In (data output from master).
## NRST ##
* NRST is the reset pin
* It has an internal pullup and does not require an external connection
* It's an Input and Output: it pulls low externally on all system resets
# BOOT #
Pins BOOT0 and BOOT1 select how the STM32 starts.   

| BOOT1 | BOOT0 | Boot mode |   
|-----|------|----|
| X 	| 0 |User Flash memory |
| 0	| 1 |System memory (bootloader) |
| 1 	| 1 |Embedded SRAM |

## JTAG ##
A JTAG interface is a special interface added to a chip. Depending on the version of JTAG, two, four, or five pins are added. The four and five pin interfaces are designed so that multiple chips on a board can have their JTAG lines daisy-chained together if specific conditions are met.The two pin interface is designed so that multiple chips can be connected in a star topology. In either case a test probe need only connect to a single "JTAG port" to have access to all chips on a circuit board.
* _VCC_ supplies power 3.3v
* _GND_(ground) is the reference potential
* _TDI_ is the Test Data In
* _TDO_ is Test Data Out
* _TCK_ is the Test Clock
* _TMS_ is the Test Mode Select
* _TRST_ is the  Test Reset) optional.

  
* The STM32 has built the needed resistors built in. 
* The only necessary part is a capacitor on the RST line connected to ground that ensures that the line is stable, to prevent unwanted resets of the chip.   
## ADC ##
Analog-to-digital converters (ADCs)there are three 12-bit analog-to-digital converters are embedded and each ADC shares up to 16 external channels, performing conversions in the single-shot or scan mode. In scan mode, automatic conversion is performed on a selected group of analog inputs.Additional logic functions embedded in the ADC interface allow:
* Simultaneous sample and hold
* Interleaved sample and hold   

The ADC can be served by the DMA controller. An analog watchdog feature allows very precise monitoring of the converted voltage of one, some or all selected channels. An interrupt is generated when the converted voltage is outside the programmed thresholds.   
## SWD ##
Serial Wire Debug (SWD) provides a debug port for severely pin limited packages, often the case for small package microcontrollers but also complex ASICs where limiting pin-count is critical and can be the controlling factor in device costs.   
SWD provides an easy and risk free migration from JTAG as the two signals, SWDIO and SWCLK, are overlaid on the TMS and TCK pins, allowing for bi-modal devices that provide the other JTAG signals.   
 These extra JTAG pins are available for other uses when in SWD mode.
## List of Components ##
|S.No.|Part Number|Qty|Schematic Reference|Description|Use|
|-----|------|----|-------|----------------|------------|
| 1     | STM32F446RET6       | 1 | U1 |The STM32F446RET6 device is based on the high-performance ARM Cortex-M4 32-bit RISC core operating at a frequency of up to 180 MHz. It has three 12-bit ADCs, two DACs, a low-power RTC, twelve general-purpose 16-bit timers including two PWM timers for motor control and two general-purpose 32-bit timers. It supports many advanced communication interfaces such as I2C, I2S, SPI, USART, UART, CAN etc.   |Due to more interfaces, we decided to choose this microcontroller.|  
| 2      | TPSA475K016R2000    | 2 | C6,C11| TPSA475K016R2000 is a polarised capacitor having the value of 4.7uF. It has Low ESR series of robust Mn02 solid electrolyte capacitors.  CV range: 0.15-1500μF / 2.5-50V.      | Especially, this capacitor has Low ESR values.      |   
| 3      | 53261-0371      | 1 | P7    | 53261-0371 is a 3 pin Pico blade.     | The plug-in is fixed i.e. mechanically secured and it cannot be reversed. In order to avoid damage to the components, this picoblade is used.      | 
| 4     | FTSH-105-01-L-DV      | 1 |  P9   | JTAG is used to provide access to the programming functions.      |  It is a programmer’s interface.     | 
| 5      | B3S-1000P      | 2 |  SW1,SW2   |  B3S-1000P is a Surface Mount Tactile Switch for High Density Packaging. It has Surface-mounting terminals for high-density mounting and ground terminal is available to protect against static electricity.    | These switch buttons are pressed according to the program and are used to interact with the board.      | 
| 6      | 1655     | 4 | D5,D6,D7,D8 | WS2812B is a intelligent control LED light source that the control circuit and RGB chip are integrated in a package of 5050 components. It internally included intelligent digital port data latch and signal reshaping amplification drive circuit.     |  LED with low driving voltage, high brightness, scattering angle is large, good consistency, low power and has other advantages. This is used because it is easily programmable.    | 
| 7      | 598-8120-107F      |   2 | D1,D3   | 598-8120-107F is a surface mount single color LED i.e. red.  It has a forward DC current of 30mA and power dissipation of 100mW. At operating temperature of 25 °c, it provides forward voltage up to 2.6v and a reverse voltage of minimum 5v. Available as a lead free product - RoHS compliant.    | Incorporates latest LED technology, specially designed for surface mounting.      | 
| 8      | 598-8170-107F      |  2  | D2,D4    |  598-8170-107F is a surface mount micro LED i.e. Green color. It provides maximum forward voltage of 2.4V. RoHS compliant.     |Uses latest AllnGaP and INGaN technology.       | 
| 9    | RC0603FR-0768R1L      |  3  |  R7,R8,R10   |   RC0603FR-0768R1L is a resistor for LED which has a voltage of 3.3v and a general purpose chip resistor. This specification describes RC0603 series chip resistors with lead-free terminations made by thick film process. Maximum working voltage is 50v. The operating temperature range is between -55 °c to +155 °c.| Resistor 3.3v      | 
| 10      |   RC0603FR-07150RL   | 1   |   R9  |  RC0603FR-07150RL is a resistor for led which has a voltage of 5v and it is a general purpose chip resistor. This specification describes RC0603 series chip resistors with lead-free terminations made by thick film process. Maximum working voltage is 50v. The operating temperature range is between -55 °c to +155 °c. RoHS compliant.    |High component and equipment reliability. Also saves pcb space.       | 
| 11     |   RC0603FR-0710KL    |  4  | R1,R2,R11,R12    |  RC0603FR-0710K is a 10K Ohms resistor. This specification describes RC0603 series chip resistors with lead-free terminations made by thick film process.    |      | 
| 12      | RC0805JR-072KL      |  4  | R3,R4,R5,R6    | RC0805JR-072KL is a 2K Ohms resistor. RoHS compliant. |     | 
| 13    |   CC0603KRX7R9BB104   |   12 |C1,C2,C3,C4,C5,C7,C8,C9,C10,C12,C13,C14    |CC0603KRX7R9BB104 is a 100nF surface mount general purpose ceramic multilayer capacitor. Dielectric X7R series chip capacitors with lead free terminations. This capacitor tolerates voltage from 6.3v to 50v. It has a capacitance range of 100 pF to 22 µF and a capacitance tolerance of ±5%, ±10%, ±20%. RoHS compliant and Halogen free.       | It has high capacitance value.      | 
| 14     |     PPTC041LGBN-RC     | 4   |   P1,P2,P3,P8  | PPTC041LGBN-RC Conn 1*4 are female right angle headers having 3 Amps current rating. This connectors having pin pitch 2.5 mm. Available in straight, right angle and SMT. Uses insulator material: PBT and Nylon.      |  These connectors are used for UART and I2C.     | 
| 15      |   PPTC031LGBN-RC    | 4   |  P4,P5,P6,P7   | PPTC031LGBN-RC Conn 1*3 are female right angle headers with 2.54mm spacing and having 3 Amps current rating. RoHS compliant.      | These connectors are used for ADC, RGB and power.      |   
 
# Printed Board #
![Printed MPB Front View](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/MPB%20-1.jpg)   ![Printed MPB Back view](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/MPB-2.jpg)





References:

[1] STM32F446RET6 -
http://www.mouser.com/ds/2/389/stm32f446mc-956216.pdf

[2] TPSA475K016R2000 -
http://datasheet.octopart.com/TPSA475K016R2000-AVX-datasheet-65568172.pdf

[3] B3S-1000P -
http://datasheet.octopart.com/B3S-1000P-Omron-datasheet-10854676.pdf

[4] WS2812 -
http://datasheet.octopart.com/ADA1655-Adafruit-Industries-datasheet-32028139.pdf

[5] 598-8120-107F -
http://datasheet.octopart.com/598-8120-107F-Dialight-datasheet-547183.pdf

[6] 598-8170-107F -
http://datasheet.octopart.com/5988170107F-Dialight-datasheet-8392194.pdf

[7] RC0603FR-0768R1L -
http://datasheet.octopart.com/RC0603FR-0768R1L-Yageo-datasheet-118562.pdf

[8] RC0603FR-07150RL -
http://datasheet.octopart.com/RC0603FR-07150RL-Yageo-datasheet-8328172.pdf

[9] PPTC041LGBN-RC -
http://datasheet.octopart.com/PPTC041LGBN-RC-Sullins-datasheet-41308905.pdf

[10] PPTC031LGBN-RC -
http://datasheet.octopart.com/PPTC031LGBN-RC-Sullins-datasheet-11567.pdf



### Power ###
* 3.3volt power supply
* VBat pin for secondary external/backup battery supply
* Connect all the supply pins to power or ground.
* Put a 0.1uF decouple capacitor on each positive supply pin, and put it as close to the chip on your PCB as possible.
* The 4.7uF decouple capacitor has to be near and connected to the VDD3 pin (see the respective power supply scheme in the datasheet of the exact chip you are using)
* Important: even if you are not using the analog part of the chip you have to connect the power supply to the VDDA and VCCA pins otherwise the chip will have unpredicted behaviour



