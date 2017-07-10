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
## Interfaces of  Micro controller. 
## I2C:
* I2C is connected to  Sonar sensor and Optical flow sensor.   
* It is an open-drain/open-collector communication standard which implies integrated circuits (IC’s) with different voltage supply rails can be connected for communication. 
* Out of Four I2C bus interfaces two are used that can operate in MultiMate and slave modes. These support the standard (up to 100 KHz) and fast (up to 400 KHz) modes.   
* I2C requires a mere two wires but those two wires can support up to 1008 slave devices.
* I2C can support a multi-master system, allowing more than one master to communicate with all devices on the bus.
* It can be fairly trivially implemented in software.   
****Pull up Resistor Value Calculation****   
> A strong pull-up (small resistor) prevents the I2C pin on an IC from being able to drive low. The VOL level that can be read as a valid logical low by the input buffers of an IC determines the minimum pull-up resistance [RP (min)]. RP (min) is a function of VCC, VOL (max), and IOL.   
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
## BOOT
* The embedded boot loader is located in the System memory and is programmed by ST during production.
* It is used to reprogram the Flash memory using one of the following serial interfaces.
* Boot from user Flash or system memory or embedded SRAM
* BOOT0 and BOOT1 are connected to VDD via Resistor on order to never leave them floating.  
* In order to be high via jumper BOOT0and BOOT1 are connected to ground via 10K resistors.
## Debug management
* The Host/Target interface is the hardware equipment that connects the host to the application board. 
* SWJ debug port (serial wire and JTAG) debug port that combines a JTAG-DP (5-pin) interface and a SW-DP (2-pin) interface.
* The JTAG debug port (JTAG-DP) provides a 5-pin standard JTAG interface to the AHPAPport
* JTAG connector - for programming and debugging.
* The JTAG connection provides direct access to the otherwise hidden CPU core
* The JTAG interface consumes no system I/O ports
* The JTAG debug method uses little or no system memory allocation
* The JTAG connection does not require target system power
* A JTAG debug session can reset and/or initialize the system
## Tactile Switch
* The NRST pin input driver uses CMOS technology.
* It is connected to a permanent pull-up resistor, RPU
* NRST connection includes a 100nF capacitor to ground.
* The external capacitor on NRST placed as close as possible to the device.
* The reset network protects the device against parasitic resets.
* The user must ensure that the level on the NRST pin can go below the VIL(NRST) max level 3.6V and above1.7V.Otherwise the reset is not taken into account by the device.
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

***
## Power Supply Scheme
* The V_DD pins must be connected to VDD with external decoupling capacitors: one single Tantalum or Ceramic capacitor (min. 4.7 μF typ.10 μF) for the package + one 100 nF Ceramic capacitor for each V_DD pin.
* The VBAT pin can be connected to the external battery (1.65 V < VBAT < 3.6 V). If no external battery is used, it is recommended to connect this pin to VDD with a 100 nF external ceramic decoupling capacitor.
* The V_DDA pin must be connected to two external decoupling capacitors (100 nF Ceramic + 1 μF Tantalum or Ceramic).
* The V_REF+ pin can be connected to the VDDA external power supply. When external reference voltage is applied on VREF+, a 100 nF and a 1 μF capacitors must be connected on this pin. In all cases, VREF+ must be kept between (V_DDA-1.2 V) and VDDA with minimum of 1.7 V.
* These capacitors are placed as close as possible to, or below, the appropriate pins on the underside of the PCB to ensure good operation of the 
* When the voltage regulator is enabled, VCAP1 pins must be connected to  1*4.7 μF LowESR < 1Ω Ceramic capacitor.
VBAT_1
The VBAT pin allows to power the device VBAT domain from an external battery, an external supercapacitor, or from VDD when no external battery and an external supercapacitor are present.
VBAT operation is activated when VDD is not present.
The VBAT pin supplies the RTC, the backup registers and the backup SRAM.
When PDR_ON pin is not connected to VDD (Internal Reset OFF), the VBAT functionality is no more available and VBAT pin should be connected to VDD.


## LED
* D1, D3 are surface mounted Red LED’s      
* D2, D4 it is a surface mount micro Green LED    
* A typical red or green LED drops about 2 volts. 
* Blue LEDs drop more, typically around 3 volts. 
* In order to decrease the Voltage drop in the circuit we choosed only Red and Green.
D5,D6,D7,D8 are WS2812B LED’s which are  intelligent control LED light sources that the control circuit and RGB chip are integrated in a package of 5050 components. It internal includes intelligent digital port data latch and signal reshaping amplification drive circuit.   
To limit the current in the LED to a safe value we use resistors for LED’s.      
Their resistor value for LED is estimated using the formula    
> R=((Vs-Vf)/I) ohms   
> R=Resistance to be calculated    
> i = LED forward current in Amps (found in the datasheet)   
> Vf = LED forward voltage drop in Volts (found in the datasheet)   
> Vs = supply voltage    
## Connectors:    
* 1*4 female right angle conn header having 3 Amps current rating.    
 Usage: UART and I2C   
* 1*3 female right angle conn header having 3 Amps current rating.    
Usage: ADC, RGB and power.   
Reasons for choosing:   
* Easy to connect   
* Appropriate space for soldering.
* Availability in Right angled and straight   
## Dimensions and Calculations.   
The Current Micro controller processing Board Dimensions   
* Board length = 60.000 mm  
* Board width = 45.000 mm   
**Trace Width**    
Inputs:-
> Current = 1 Amp       
> Thickness = 2oZ/ft^2   
> Temperature rise = 10 degree Celsius      
> Ambient temperature = 25 degree Celsius      
> Trace Length = 60.000 mm   
Output:-
The required trace width is calculated using [Trace width calculator](http://circuitcalculator.com/wordpress/?p=25%2F)
Trace width = 0.150mm          


# **Power distribution board**
* PDB distributes power throughout the quadcopter.
* A voltage regulator on PDB provides a convenient way to power auxiliary equipment on quadcopter such as to LED's, WS2812B, JTAG, autopilot, sensors, telemetry and microcontroller.
* Battery is connected to Voltage regulators via pins.
* The external battery of 12V is connected to voltage regulator which can be stepped down to 3.3V and 5V.    
PDB specifications:-
* Board Length - 50.800mm
* Board Width - 30.400mm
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

Output:-
The required trace width is calculated using[Trace width calculator](http://circuitcalculator.com/wordpress/?p=25%2F) 
Trace width = 0.532mm      

2) Current = 1 Amp
* Thickness = 2oZ/ft^2
* Temperature rise = 10 degree Celsius
* Ambient temperature = 25 degree Celsius
* Trace Length = 50.800mm  

Output:-  
The required trace width is calculated using[Trace width calculator](http://circuitcalculator.com/wordpress/?p=25%2F) 
Trace width = 0.150mm  
  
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

Output:-  
The required trace width is calculated using[Trace width calculator](http://circuitcalculator.com/wordpress/?p=25%2F) 
Trace width = 0.150mm  

### Why Power Distribution Board and Telemetry is not placed on microcontroller processing board?   
* Due to less Space
* Easy Understanding 

 
