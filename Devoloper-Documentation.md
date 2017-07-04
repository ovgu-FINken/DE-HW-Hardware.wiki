# **Microcontroller Processing Board**
## Reasons for Choosing ARM Cortex M4 based Microcontroller:

 ###
* ARM execute most instructions in a single clock cycle.   
* ARM have the best compiler and application support, including free GCC compilers.   
* ARM has a 16 and/or 32 bit architecture. The others are byte (8-bit) architecture.   
* Bus width: 32-bit mostly also available in 64-bit.   
* Communication Protocols: UART, USART, LIN, I2C, SPI, CAN, USB, Ethernet, I2S, DSP.   
* Speed: 1 clock/ instruction cycle   
* Memory: Flash, SDRAM, EEPROM   
* Memory Architecture: Modified Harvard architecture   
* Power Consumption: Low   
* For fast computing, large number of timer and ADC's then ARM is perfectly suitable.
## Why STM32F446RET6? 

  ##
The STM32F446RET6 Micro Controller devices are based on the high-performance ARM Cortex-M4 32-bit which has the operating Frequency 168 MHz (uses internal clock) and Flash 512kB & Ram 128kB.These devices have 64 terminals and support Flash Programability,can be surface mounted and Uses CMOS technology.


|Package|LQFP 64 10x10x0.5mm |
|------|----|
| Core | ARM Cortex-M4 |
| Operating Frequency (MHz) (Processor speed) | 168 (Uses Internal Clock ) |
| FLASH Size (kB) (Prog) | 512 |
|Internal RAM Size (kB)  | 128 |
|Timers (16 bit) typ|12|
|Timers (32 bit) typ|2|
|Other timer functions|24-bit downcounter,2xWDG,RTC|
|A/D Converters (12-bit channels) |16|
|D/A Converters  (12 bit) Type|2|
|I/Os (High Current) |50|
|I2C Type|4|
|SPI Type|4|
|I2S Type|3|
|CAN  Type|2|
|USB Type|USB OTG FS,USB OTG FS + USB OTG FS/HS|
|USART  Type|4|
|UART Type|4|
|Additional Serial Interfaces|HDMI CEC,SAI|
|Parallel Interfaces |FMC,Quad SPI,SDIO|
|Supply Voltage (V) min|1.8|
|Supply Voltage (V) max|3.6|
|Supply Current (µA) (Lowest power mode) type|1.12|
|Supply Current (µA) (Run mode (per Mhz)) type|167|
***
### Why Internal Clock?
* Internal synchronization is usually done through sync protocols which allow a compute cluster to sync up their local clocks. The machines agree on using a common time.
* STM32F446 series MCUs have ALL 16MHz RC oscillator inside which can be used for PLL input clock.
* No need of Extra connections.
* On reset the 16 MHz internal RC oscillator is selected as the default CPU clock. The application can then select as system clock either the RC oscillator or an external 4-26 MHz clock source.   
* This clock can be monitored for failure. If a failure is detected, the system automatically switches back to the internal RC oscillator and a software interrupt is generated.    
* This results in the delay of message and may lead to error.Finally, message omissions and process crashes contribute to the difficulty of the clock. Such a bound cannot be guaranteed in asynchronous distributed systems which are characterized by having no a priori known maximum message transmission delay.   
* In order to prevent these problems we used internal clock in which a software interrupt cannot be generated.
### Why not External clock?
* The oscillator frequency only ranges between 4MHz to 26MHz.   
* Need one Resistor , two Capacitors  and a crystal to  design.   
* Need more efforts to connect near to the Micro controller.
***
## Interfaces Used in Micro controller for this project 


| I2C | USART/UART |SPI|  NRST | JTAG | SWD | ADC | BOOT |
|----|----|---|----|----|----|---|----|
***
## I2C:
It is an open-drain/open-collector communication standard which implies integrated circuits (IC’s) with different voltage supply rails can be connected for communication. Out of Four I2C bus interfaces two are used that can operate in MultiMate and slave modes. These support the standard (up to 100 KHz) and fast (up to 400 KHz) modes.
Pull-up resistors of value 2KOhms are connected in series.
### Why Pull up Resistor?
Pull-up resistors are resistors used in logic circuits to ensure a well-defined logical level at a pin under all conditions. Digital logic circuits have three logic states: high, low and floating (or high impedance).Pull-up resistors are not a special kind of resistors; they are simple fixed-value resistors connected between the voltage supply (usually +5V) and the appropriate pin, which results in defining the input or output voltage in the absence of a driving signal.
In bipolar logic families which operate at operating at 5V, the typical pull-up resistor value is 1-5 kΩ.   
### Pull up Resistor Value Calculation
A strong pull-up (small resistor) prevents the I2C pin on an IC from being able to drive low. The VOL level that can be read as a valid logical low by the input buffers of an IC determines the minimum pull-up resistance [RP (min)]. RP (min) is a function of VCC, VOL (max), and IOL.   
[R_pmin=(Vcc-Vol(max) )/Iol(max)](http://www.ti.com/lit/an/slva689/slva689.pdf)     
Rpmin	=Minimum resistor value    
Vcc	= Input voltage   
Vol	= Voltage output    
Iol 	= Induced current   
[Rpmax   =Tr/(0.8473*Cb )](https://rheingoldheavy.com/i2c-pull-resistors/)   
Rpmax	= Maximum resistor value    
Tr 	= Rise time of both SDA and SCL signals   
Cb 	= Capacitive load for each bus line    
The capacitive load for each bus is calculated using the calculator [WWW.Calculator.de]    
We can select any available resistor value between Rpmin and Rpmax.The resistor which  we select should always be higher than Rpmin because of burnout issues.   
We can select any available resistor value between Rpmin and Rpmax.   
Resistor for user Button and Reset button are calculated using the values in data sheet of [STM32](http://www.st.com/content/ccc/resource/technical/document/datasheet/65/cb/75/50/53/d6/48/24/DM00141306.pdf/files/DM00141306.pdf/jcr:content/translations/en.DM00141306.pdf)page number:123 

Resistors for BOOT0 and BOOT1 values are determined using the data sheet [AN4488](http://www.st.com/content/ccc/resource/technical/document/application_note/76/f9/c8/10/8a/33/4b/f0/DM00115714.pdf/files/DM00115714.pdf/jcr:content/translations/en.DM00115714.pdf)page number:27   

## USART/UART
   ###
The USART1 is able to communicate at speeds from 5.62 Mbit/s to 11.25 Mbit/s.
Then UART4 is able to communicate at speeds from 2.81 Mbit/s to 5.62 Mbit/s.
USART1 is connected to IR Distance Sensor 
UART4 is connected to Autopilot board.
USART provides the interface necessary for communication with other serial devices. 
A USART offers the option of synchronous mode. 
Synchronous mode requires both data and a clock. 
Asynchronous mode requires only data.
## Additional Components and their Specifications 
### Capacitors:
The power supply pair (VDD/VSS, VDDA/VSSA...) decoupled with filtering ceramic capacitors These capacitors are placed as close as possible to, or below, the appropriate pins on the underside of the PCB to ensure good operation of the device.

### Why decoupling Capacitor?
A decoupling capacitor’s job is to suppress high-frequency noise in power supply signals. They take tiny voltage ripples, which could otherwise be harmful to delicate ICs, out of the voltage supply. A decoupling capacitor can briefly supply power at the correct voltage. They can temporarily act as a power source, bypassing the power supply.

### Why different capacitors?
 It’s not uncommon to use two or more different-valued, even different types of capacitors to bypass the power supply, because some capacitor values will be better than others at filtering out certain frequencies of noise.
### Why Un-Polarized capacitors?
A Un-polarized ("non polar") capacitor is a type of capacitor that has no implicit polarity it can be connected either way in a circuit. Ceramic, mica and some electrolytic capacitors are non-polarized. 
### Why Polarized capacitor?
A polarized ("polar") capacitor is a type of capacitor that have implicit polarity. It can only be connected one way in a circuit. Polarized capacitors are generally electrolytic.    
 ### Decisions made on Reading Data sheet of [STM32F446RET6](http://www.st.com/content/ccc/resource/technical/document/datasheet/65/cb/75/50/53/d6/48/24/DM00141306.pdf/files/DM00141306.pdf/jcr:content/translations/en.DM00141306.pdf)   
* When we are using a Single V_CAP pin the Capacitance of external capacitor 4.7µF (Pg no:79)  
* All main power (VDD, VDDA) and ground (VSS, VSSA) pins are connected to the external power supply, in the permitted range. (Pg no:146)  
* VDDA and VSSA must are connected to VDD and VSS, respectively.   
* The external capacitor on NRST placed as close as possible to the device.

## LED   
D1, D3  are surface mounted Red LED’s. They have a forward DC current of 30mA providing forward voltage up to 2.6v and a reverse voltage of minimum 5v.These LED’s are connected to 3.3V and 5V in order to know current flow. The Led and GND are connected with the Resistors R7&R9 respectively.   
D2,D4 it is a surface mount micro Green LED . It provides maximum forward voltage of 2.4V. Uses latest AllnGaP and INGaN technology.These LED’s are connected to PC0 and PC1 Resistors R8 and R10 are connected between GND and the LED.
D5,D6,D7,D8 are WS2812B LED’s which are  intelligent control LED light sources that the control circuit and RGB chip are integrated in a package of 5050 components. It internal include intelligent digital port data latch and signal reshaping amplification drive circuit.
### Why Resistor in LED?   
To limit the current in the LED to a safe value we use resistors for LED’s.   


Their resistor value for LED is estimated using the formula    
R=((V-1.8)/I) ohms   
R=Resistance to be calculated   
V= Input Voltage    
1.8 is the lowest power supply    
I= induced current 
## Voltage Regulator:   
MP1700T-3002E/TT is the voltage regulator selected.   
Why?   
Because,    
VIn Range  = 2.3V to 6.0V   
VOut Range = 1.2V to 5.0V   
* Low Drop Out voltage    
* Standard out put options    
* Stable with 1.0µF Ceramic output capacitor    
* Short Circuit Protection.
## Connectors:    
* 1*4 female right angle conn header having 3 Amps current rating.    
 Usage: UART and I2C   
* 1*3 female right angle conn header having 3 Amps current rating.    
Usage: ADC, RGB and power.   
Reasons for choosing:   
* Easy to connect   
* Appropriate space for soldering.
* Availability is Right angled and straight   
## Dimensions and Calculations.
The Current Micro controller processing Board is having dimensions of 6 * 4.5 cm.   
**Trace Width**    
The required trace widths are calculated using[Trace width calculator](http://circuitcalculator.com/wordpress/?p=25%2F)   
using the following as inputs   
Current = 2.5Amps       
Thickness = 2.8 mill   
Temperature rise = 10 degree Celsius      
Ambient temperature = 25 degree Celsius      
Trace Length = 70um        


# **Power distribution board**
* PDB distributes power throughout the quadcopter.
* A voltage regulator on PDB provides a convenient way to power auxiliary equipment on quadcopter such as to LED's, WS2812B, JTAG, autopilot, sensors, telemetry and microcontroller.
* Battery is connected to Voltage regulators via pins.
* The external battery of 12V is connected to voltage regulator which can be stepped down to 3.3V and 5V.    
PDB specifications:-
* Board Length - 50.800mm
* Board Width - 30.400mm
* Resistivity of a copper trace is calculated by :-    
R = ρ l/A   
Where  ρ= 1.68×10−8 ohm meter.
* Number of female header pins:- 6( 1 * 4), 1(1 * 2) and 4 GND pads.
* Pololu Voltage regulators ( step-down)   
D24V10F3 - 3.3V   
D24V10F5 – 5V   
### Calculation of trace width   
Inputs:   
1) Current = 2.5Amps   
* Thickness = 2oZ/ft^2   
* Temperature rise = 10 degree Celsius   
* Ambient temperature = 25 degree Celsius   
* Trace Length = 50.800mm   
The trace width is calculated as follows:   
First, the Area is calculated:   
Area[mils^2] = (Current[Amps]/(k * (Temp_Rise[deg. C])^b))^(1/c)      
             = (2.5/0.048 * (10^0.44))^(1/0.725)   
                      = 57.67   
Then, the Width is calculated:   
Width[mils] = Area[mils^2]/(Thickness[oz] * 1.378[mils/oz])   
                    = 57.67/2 * 1.378    
                    = 20.92 mils   
                    = 0.532mm    
So, the required trace width for external layers = 0.532mm      
For IPC-2221 external layers: k = 0.048, b = 0.44, c = 0.725   
where k, b, and c are constants resulting from curve fitting to the IPC-2221 curves   

2) Current = 1 Amp
* Thickness = 2oZ/ft^2
* Temperature rise = 10 degree Celsius
* Ambient temperature = 25 degree Celsius
* Trace Length = 50.800mm
The trace width is calculated as follows:   
First, the Area is calculated:    
Area[mils^2] = (Current[Amps]/(k * (Temp_Rise[deg. C])^b))^(1/c)    
                      = (1/0.048 * (10^0.44))^(1/0.725)    
                      = 16.29   
Then, the Width is calculated:    
Width[mils] = Area[mils^2]/(Thickness[oz] * 1.378[mils/oz])   
                    = 16.296 /2 * 1.378   
                    = 5.912mils   
                    = 0.150mm   
So, the required trace width for external layers = 0.150mm  
For IPC-2221 external layers: k = 0.048, b = 0.44, c = 0.725    
where k, b, and c are constants resulting from curve fitting to the IPC-2221 curves
   
The required trace widths are calculated from:[Trace width calculator](http://circuitcalculator.com/wordpress/?p=25%2F) 
  
### Why pololu voltage regulators are preferred?
* Pololu is a step down voltage regulator.
* They are switching regulators (also called switched-mode power supplies (SMPS) or DC-to-DC converters) with typical efficiencies between 80% and 93%, which is much more efficient than linear voltage regulators, especially when the difference between the input and output voltage is large.
* These regulators have a power-save mode that activates at light loads and a low quiescent (no load) current draw, which make them well suited for applications that are run from a battery. 
* The regulators feature short-circuit/over-current protection, and thermal shutdown helps prevent damage from overheating.   
# Telemetry 
Telemetry (deRFmega128-22A02) is the automatic measurement and wireless transmission of data from remote sources.   Telemetry Specifications:-
* Board Length – 49.530 mm
* Board Width – 39.370 mm
* JTAG – It is a Programmable interface
* 1*4 Socket strip angled – Used to connect Auto-pilot board.   
**Calculation of trace width**   
Inputs:
* Current = 1 Amp
* Thickness = 2oZ/ft^2
* Temperature rise = 10 degree Celsius
* Ambient temperature = 25 degree Celsius
* Trace Length = 49.530mm   
The trace width is calculated as follows:   
First, the Area is calculated:   
Area[mils^2] = (Current[Amps]/(k*(Temp_Rise[deg. C])^b))^(1/c)    
                      = (1/0.048*(10^0.44))^(1/0.725)   
                      = 16.29   
Then, the Width is calculated:   
Width[mils] = Area[mils^2]/(Thickness[oz]*1.378[mils/oz])   
                    = 16.296 /2*1.378   
                    = 5.912mils   
                    = 0.150mm  
So, the required trace width for external layers = 0.150mm   
For IPC-2221 external layers: k = 0.048, b = 0.44, c = 0.725   
where k, b, and c are constants resulting from curve fitting to the IPC-2221 curves      
The required trace widths are calculated from:[Trace width calculator](http://circuitcalculator.com/wordpress/?p=25%2F)   
### Why Power Distribution Board and Telemetry is not placed on microcontroller processing board?   
* Due to less Space
* Easy Understanding 

 
