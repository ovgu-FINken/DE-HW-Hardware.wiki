# **Microcontroller Processing Board**

***
## Why STM32?
* STM provide a massive set of libraries for each of their processors. 
* STM32 have the Read protect functionality, which can help you protect your IP to some extent.
* STM32 is more of a very low power optimized processor, capable of running at very low speeds at low power.
* The STM32 platform provide debugging capability which severely limits the development of more complex systems.
* Provides a foundation for building a vast range of embedded systems from simple battery powered dongles to complex real-time systems such as Quad copter autopilots.
* This component family includes dozens of distinct con- figurations providing wide-ranging choices in memory sizes, available peripherals, performance, and power. 
* Supports a real-time operating system.
* The components are sufficiently inexpensive.
* The STM32 is cheaper and compatible with our requirement.
* We had selected Package	LQFP 64 10x10x0.5mm because it perfectly met our requirement.

### Why Internal Clock?
We opted for internal clock because if we use external clock then it has the following conditions 
* The oscillator frequency only ranges between 4MHz to 26MHz.
* Need for one Resistor , two Capacitors and a crystal to design.
* Need more efforts to connect near to the Micro controller.

***
## Interfaces Used in Micro controller for this project 
## I2C:
* I2C is connected to  Sonar sensor and Optical flow sensor.   
* It is an open-drain/open-collector communication standard which implies integrated circuits (IC’s) with different voltage supply rails can be connected for communication. 
* Out of Four I2C bus interfaces two are used that can operate in MultiMate and slave modes. These support the standard (up to 100 KHz) and fast (up to 400 KHz) modes.   
* I2C requires a mere two wires but those two wires can support up to 1008 slave devices.
* I2C can support a multi-master system, allowing more than one master to communicate with all devices on the bus.
* It can be fairly trivially implemented in software.
### Pull up Resistor Value Calculation
A strong pull-up (small resistor) prevents the I2C pin on an IC from being able to drive low. The VOL level that can be read as a valid logical low by the input buffers of an IC determines the minimum pull-up resistance [RP (min)]. RP (min) is a function of VCC, VOL (max), and IOL.   
[R_pmin=(Vcc-Vol(max) )/Iol(max)](http://www.ti.com/lit/an/slva689/slva689.pdf)     
Rpmin	=Minimum resistor value    
Vcc	= Input voltage    
Vol	= Voltage output    
Iol 	= Induced current   
[V=I.R](https://learn.sparkfun.com/tutorials/pull-up-resistors)   
Rpmax=V/I      
Rpmax=Maximum resistor value    
V=Voltage   
I= Induced Current   
By calculating we had the values Rpmin=1533ohms;Rpmax=2500ohms.   
 Rpmin<R<Rpmax   
Where R is the required resistor value.     
We can select any value between Rpmin and Rpmax as R but eventually it should satisfy the trade-off between Speed and Power supply.    
We had the options of available resistors  like 1.8Kohms,2.0Kohms,2.2Kohms.   
Since 1.8Kohms is very much near to Rpmin and 2.2kohms is near to Rpmax which eventually creates  strong pull-up and  a weak pull-up.   
In order to eliminate a higher speed because of smaller RC delay, and a larger lower power consumption we selected 2K ohms resistor which gives the best output.   
## USART/UART
   ###
* USART1 is connected to IR Distance Sensor 
* UART4 is connected to Autopilot board.
* The USART1 is able to communicate at speeds from 5.62 Mbit/s to 11.25 Mbit/s.
* Then UART4 is able to communicate at speeds from 2.81 Mbit/s to 5.62 Mbit/s.
* USART provides the interface necessary for communication with other serial devices. 
* A USART offers the option of synchronous mode. 
* Synchronous mode requires both data and a clock. 
* Asynchronous mode requires only data.
## SPI   
* SPI1 is connected to Ranging Sensor.
* SPI1 can communicate at up to 45 Mbits/s.
* The 3-bit prescaler gives 8 master mode frequencies and the frame is configurable to 8 bits or 16 bits. 
* The hardware CRC generation/verification supports basic SD Card/MMC modes.   
* Arbitrary choice of message size, content, and purpose
* Extremely simple hardware interfacing & software implementation
* Typically lower power requirements,no need of Transceivers
* Signals are unidirectional  
## JTAG
* The JTAG connection provides direct access to the otherwise hidden CPU core
* The JTAG interface consumes no system I/O ports
* The JTAG debug method uses little or no system memory allocation
* There is no monitor to crash along with a system crash
* The JTAG connection does not require target system power
* A JTAG debug session can reset and/or initialize the system
## BOOT
## Decoupling capacitors
* The power supply pair (VDD/VSS, VDDA/VSSA...) decoupled with filtering ceramic capacitors These capacitors are placed as close as possible to, or below, the appropriate pins on the underside of the PCB to ensure good operation of the device.
## LED
D1, D3  are surface mounted Red LED’s. They have a forward DC current of 30mA providing forward voltage up to 2.6v and a reverse voltage of minimum 5v.These LED’s are connected to 3.3V and 5V in order to know current flow. The Led and GND are connected with the Resistors R7&R9 respectively.   
D2,D4 it is a surface mount micro Green LED . It provides maximum forward voltage of 2.4V. Uses latest AllnGaP and INGaN technology.These LED’s are connected to PC0 and PC1 Resistors R8 and R10 are connected between GND and the LED.
D5,D6,D7,D8 are WS2812B LED’s which are  intelligent control LED light sources that the control circuit and RGB chip are integrated in a package of 5050 components. It internal include intelligent digital port data latch and signal reshaping amplification drive circuit.


 

## Additional Components and their Specifications 
### Capacitors:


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

 
