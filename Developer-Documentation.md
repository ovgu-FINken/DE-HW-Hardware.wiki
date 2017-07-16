# **Microcontroller Processing Board**

***
## STM32   
STM32F446RET6 Provides massive set of libraries.   
It is cheap and  less than 10$.   
The complex software can be easily implemented.    
The LQFP package  is used because it is having 64pins.
It works with the  voltage supply of 3.3V which is given to the microcontroller through vdd pins.  

### Why Internal Clock?
We opted for internal clock because if we use external clock then it has the following conditions 
* The oscillator frequency only ranges between 4MHz to 26MHz.
* Need for one Resistor , two Capacitors and a crystal to design.
* Need more efforts to connect near to the Micro controller.

***
## Interfaces of  Micro controller. 
## I2C:
I2C is used for  Sonar sensor and Optical flow sensor.       
I2C also offers better support for communication with on-board devices that are accessed on an occasional basis.Since Sonar and optical Sensor are devices that are occasionally accessed and requires data transmission we have connected those devices to I2C interface.I2C interface be fairly trivially implemented in software.   
****Pull up Resistor Value Calculation****     
[R_pmin=(Vcc-Vol(max) )/Iol(max)](http://www.ti.com/lit/an/slva689/slva689.pdf)     
Rpmin	=Minimum resistor value    
Vcc	= Input voltage  
Vol	= Voltage output 
Iol 	= Induced current   
_Input_: Vcc=5V; Vol=0.4V; Iol=3mA   
_output_: Rpmin=1533 Ohms  
Rpmax=(Tr/0.8473*Cb)    
Rpmax=Maximum resistor value    
Tr= Rise time of both SDA and SCL signals       
Cb= Capacitive load for each bus line      
_Input_: Tr=1000nS; Cb=400 pF   
_Output_: Rpmax=2950 Ohms    
By calculating we had the values Rpmin=1533ohms;Rpmax=2950ohms. Rpmin<R<Rpmax      
Where R is the required resistor value.     
We can select any value between Rpmin and Rpmax as R but eventually it should satisfy the trade-off between Speed and Power supply.We had the options of available resistors  like 1.8Kohms,2.0Kohms,2.2Kohms and 2.7Kohms.In order to eliminate a higher speed because of smaller RC delay, and a larger lower power consumption we selected 2K ohms resistor.
## USART/UART
   ###
* USART1 is connected to IR Distance Sensor.USART can do all of the serial communication during high and low power mode.This interface is able to communicate at higher speeds compared to UART.USART interface has ability to generate clocked data.The data can be serially transferred. 
* UART4 is connected to Autopilot board.A UART generates its data clock internally to the microcontroller and synchronizes that clock with the data stream by using the start bit transition.The UART peripheral can handle low speed communications while offering a reduced energy footprint.
## SPI   
SPI1 is used to  connect Ranging Sensor. Because  SPI interface can transfer  data at higher speed between the chips on board and It is  Unidirectional through which significant margin for delays and mismatches in speed are eliminated.
 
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
* The V_DD pins are connected to VDD with external decoupling capacitors. one single Tantalum or Ceramic capacitor (min. 4.7 μF typ.10 μF) for the package + one 100 nF Ceramic capacitor for each V_DD pin.
* The VBAT pin is  connected to the external battery (1.65 V < VBAT < 3.6 V). If no external battery is used, it is recommended to connect this pin to VDD with a 100 nF external ceramic decoupling capacitor.
* The V_DDA pin is connected to two external decoupling capacitors (100 nF Ceramic + 1 μF Tantalum or Ceramic).
* The V_REF+ pin ís connected to the VDDA external power supply. When external reference voltage is applied on VREF+, a 100 nF and a 1 μF capacitors must be connected on this pin. In all cases, VREF+ must be kept between (V_DDA-1.2 V) and VDDA with minimum of 1.7 V.
* These capacitors are placed as close as possible to, or below, the appropriate pins on the underside of the PCB to ensure good operation.
* When the voltage regulator is enabled, VCAP1 pins is connected to  1*4.7 μF LowESR < 1Ω Ceramic capacitor.   
VBAT_1   
The VBAT pin allows to power the device VBAT domain from an external battery, an external super capacitor, or from VDD when no external battery and an external super capacitor are present.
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

 
