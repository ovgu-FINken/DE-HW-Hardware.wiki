## List of Requirements   
Microcontroller should be able to  provide interfaces such that:   
* Sonar sensor should be connected I2C and support frequency of 50KHz.   
* Optical Flow sensor should be connected to I2C or UART and support frequency of >=100KHz.    
* IR-Distance sensor should be connected to I2C or USART and  support frequency of 30MHz.   
* Telemetry should be connected to UART or I2C or SPI and support speed of >=2Mbps.   
* Ranging sensor should be connected to SPI.      

Microcontroller should support programmer's to program in easy and efficient way. It should provide enough speed for complex software development.   
Microcontroller should be able to provide  interface for connecting WS2812 Led's and RGB Led's (indicates the power supply and working of the board).   
Microcontroller should be cost efficient and use low-power consumption.         
The microcontroller board should be able to support extra components that are needed to be connected for efficient working.     
The microcontroller processing board should be designed with minimum length and width (according to provided layout) so that all  components should fit  into the board in parallel without disturbing the other components working on the copter (without disturbing airflow from the motors).  
The wiring from the board should not be complex and it should be easy to connect.   
## Board Design
According to the frame layout of the copter we designed Microcontroller processing board, Power distribution board and Telemetry board.   
These boards are placed in the order such that    
Microcontroller board is placed on the top of the layout.   
Telemetry board is placed under the microcontroller board.   
The Power distribution board is placed at the bottom of the layout.      
The shape of the micro controller board is bigger ( measurements as mentioned above) compared to the power distribution board and telemetry. We have chosen such specified measurement board in order to fit all the components on the board. In order to avoid complexity and to minimize the size of the microcontroller board, we designed the telemetry board separately. 
****
# **Microcontroller Processing Board**
## Dimensions    
The Current microcontroller processing board dimensions   
* Board length = 60.000 mm  
* Board width = 45.000 mm    
Distance between the holes are placed equally in square shape on microcontroller processing board   
* Length =30.50 mm  
* Width  =30.50 mm     
The board is designed in this way because it exactly fits into the layout provided and doesn't effect the working of copter motors airflow .   
**KICAD Files**  
[Extension Board .Pro](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/extensionBoard.pro)   
[Extension Board .Sch](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/extensionBoard.sch)   
[Extension Board .net](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/extensionBoard.net)   
[Extension Board .Kicadpcb](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/extensionBoard.kicad_pcb)   
## Micro contoller   
**Factors for selecting microcontroller**   
* The STM32F446RET6 provides required interfaces like I2C, UART, SPI for connecting the devices like sonar sensor,optical flow sensor, IR distance sensor, auto pilot board.   
* Software implementation is convenient and fast.      
* This micro controller can flash Led's.   
* Consumes low power providing high performance.     
* It uses low-power consumption.    
* Low cost (less than 10$).    

### Why internal Clock?
We opted for internal clock because if we use external clock then it has the following conditions: 
* The oscillator frequency only ranges between 4 MHz to 26 MHz.
* Need for one Resistor , two Capacitors and a crystal to design.
* Need more efforts to connect near to the Micro controller.
## Components   
For the efficient working of microcontroller we have to connect some additional components.   
### Capacitors    
The decoupling capacitors of 100nF are connected between VDD/VSS, VDDA/VSSA.   
A polarised capacitor of 4.7 uF is connected between VDD and GND.   
VCAP1 pin is connected to one 4.7 μF ceramic capacitor.    
To ensure good operation of the device we placed these capacitors as close as possible or below, the appropriate pins on the underside of the PCB. If we do not use these capacitors it may cause incorrect operation of the device.   
_Note:- All values from Datasheet_ [STM32F446RET6](http://www.st.com/content/ccc/resource/technical/document/datasheet/65/cb/75/50/53/d6/48/24/DM00141306.pdf/files/DM00141306.pdf/jcr:content/translations/en.DM00141306.pdf) 
### BOOT
We used BOOT pin  for boot loading purpose. It is used to flash the main memory and system memory. BOOT0 and BOOT1 are connected to VDD via 10K resistor in order to never leave them floating. In order to be high via jumper BOOT0 and BOOT1 are connected to ground via 10K resistors.
### Debug management
JTAG connector is used for programming and debugging Microcontroller and Telemetry boards. JTAG connection uses 3.3v. It connects the host and application on board.
### NRST
In order to reset and/or initialize the system we use the NRST pin. NRST connection includes a 100nF capacitor to ground. The external capacitor on NRST placed as close as possible to the device in order to prevent damage of the pin. NRST pin is connected to a permanent pull-up resistor of 10K ohms. This resistor pulls the input to a logical HIGH. If the pin was disconnected, it would float and the values would be unreliable. If it is connected to VDD directly, then a pushed down button would cause a short circuit between VDD and GND and is likely to damage pin so we used 10k ohms resistors in both the user switch and reset switch.
### Voltage Regulator     
The voltage regulator converts 5V input to 3.3V output and supplies it to microcontroller. This voltage regulator is selected because it provides specific output using only 1.0 uF capacitors and features over-current limit and over-temperature shut down which makes safe and effective working of the microcontroller.
### LED
WS2812B led's are to be connected as per the requirement of the project. It internally includes intelligent digital port data latch and signal reshaping amplification drive circuit.      
Four RGB Led's are used at the corners of the board on the front side out of which includes two RED and two GREEN led's. These different colors are chosen in order to identify the difference. Out of which one color led indicate the power supply to the board and the other color led indicate the working of the board. Red and green led's are easily available and the voltage drop in the circuit also low for these led's.    
In order to limit the current in the led to a safe value, we use resistors.      
Their resistor value for LED is estimated using the formula    
> R=((Vs-Vf)/I) ohms   
> R=Resistance to be calculated    
> i = Led forward current in mA  
> Vf = Led forward voltage drop in Volts   
> Vs = supply voltage (_all values from data sheet_)   
   
> **Test Condition 1** 
>  1) Inputs:- i = 20mA; Vf =2V; Vs =5;
>Output:- R= 150 ohms
> 2) Inputs:- i = 20mA; Vf =2V; Vs =3.3V;
> Output:- R ~ 68 ohms   
> **Test Condition 2** 
> 1) Inputs:- i = 10mA; Vf =2V; Vs =5; 
> Output:- R=300 ohms 
> 2) Inputs:- i = 10mA; Vf =2V; Vs =3.3V; 
> Output:- R ~150 ohms    

When we use resistors of 150 ohms and 68 ohms the led's are more brighter. To maintain the normal brightness, we used resistors 300 ohms and 150 ohms resistors for 5V and 3.3V supply respectively. 
### Connectors    
Different types of connectors are used to connect the interfaces and devices.   
 1 * 4 female right angle connector is used to connect the devices to  UART and I2C. 1 * 3 female right angle connector is used to connect devices to ADC, RGB and power. When we use angled connectors we can connect easily. Since we have to place three boards on the copter the wiring becomes more complex so by using these angled connector we can reduce complexity to some extent. 
## Interfaces of  microcontroller  
### I2C
We used I2C interface for connecting sonar sensor and optical flow sensor because I2C offers better support for communication with on-board devices that are accessed on an occasional basis. The software implementation of I2C interface  can be fairly trivially implemented. By default the interface select's fast mode communication(upto 400KHz). Since, sonar and optical sensors are devices that are occasionally accessed and requires better data transmission. so, we have connected those devices to I2C interface. 
For efficient working of I2C we connected the pullup resistors.    
**Pullup resistor value calculation**
> Rpmin= ((Vcc- Volmax)/Iol)    
> Vcc= Input voltage; Vol= low level output; Iol=Induced current sink   
> Vcc= 5V; Vol= 0.4V; Iol=3mA (_all values from datasheet_)    
> Rpmin= 1533Ohms   
The minimum resistor value should be 1533 ohms.    
> Rpmax= tr/(0.8473*Cb)      
> tr= Rise time of both SDA and SCL signals    
> Cb= Capacitive load for each bus line       

tr value should be taken from data sheet. Cb is the total bus capacitance. Bus capacitance can be calculated from PCB trace lengths and pin capacitance. It is quite complicated to estimate and calculate Cb. we just assumed that we can take value greater than Rpmin (due to burnout issues) but it should provide a safe maximum-resistance value. So, we thought 2k ohms resistor is best and opted it.
If the selected resistor value is too high, the line may not rise to a logical high before it is next pulled low. This is an important design consideration. The resistor which we select has to satisfy the trade-off between speed and power. we selected 2k ohms resistor, in order to eliminate a higher speed because of smaller RC delay and low power consumption.   
### USART/UART   
* We used USART1 for connecting IR distance sensor. Because, IR distance sensor works better with serial communication. USART can do all of the serial communication during high and low power mode it can support upto of 90MHz frequency. USART interface has ability to generate clocked data. The data can be serially transferred so we connected IR Distance sensor to USART1.        
* We used UART4 for connecting auto pilot board. Because, auto pilot board should be able to communicate during low speed and it has communication speed >2Mbps. Since, UART peripheral can handle low speed communications and generates data clock internally to the microcontroller. So, we connected auto pilot to UART4.
### SPI   
We used SPI1 for connecting ranging sensor. Because, SPI interface can transfer data at higher speed between the chips on board and it is unidirectional through which significant margin for delays and mismatches in speed are eliminated which helps in the better working of the ranging sensor without any delays.
### Calculation of trace width 
For any given trace on a PCB there is a maximum amount of current it can handle before failure. Here we are using 1 Amp current. Passing large currents through a trace will cause it to dissipate heat, and given enough current (and time) the trace will be destroyed by either burning or by breaking the trace.  All traces will have resistance and it is important to consider this when selecting widths. Knowing the resistance of a trace and the maximum current that will be passed through, will help which width to use.

Calculating the resistance of a trace is not trivial and can involve a lot of work. But there are many trace width calculators available online that will help to guide the choice of trace width when considering ampere capacity.   
The required trace width is calculated using [Trace width calculator](http://circuitcalculator.com/wordpress/?p=25%2F)    
![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/PCB.jpg)     
Theoretically, we obtained trace width value of 0.150mm (5.91mils)   
Practically, in extension.kicad_PCB board we use,
Default trace width = 0.20mm (7.87mils)  
For power supply trace width= 0.254mm (10mils)   

As mentioned in the above values, we have obtained minimum trace width in theoretical and maximum trace width in practical. For minimum trace width, when the power is supplied, the voltage drop is more and high amount of heat is generated making the circuit damage. In order to avoid the damage of the circuit, We have preferred bigger trace width because the voltage drop is low and less heat is generated.  
        


## **Power distribution board**
PDB distributes power throughout the quadcopter. Here, in PDB we are using two step down pololu voltage regulators in order to step down the voltages to 3.3V and 5v respectively to provide power supply to all the components in the microcontroller and telemetry board. We also use 6 ( 1*4) female right angled pins which can be connected to ensure the required power supply to the components.   
### PDB Dimensions:-   
* Board Length - 50.800mm
* Board Width - 30.400mm   
we have choosen two Pololu Voltage regulators ( step-down)   
D24V10F3 - 3.3V   
D24V10F5 – 5V   
**KICAD Files**   
[PDB.Pro](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/PGP.pro)   
[PDB.Sch](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/PGP.sch)   
[PDB.net](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/PGP.net)   
[PDB.Kicadpcb](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/PDB%20NEW.kicad_pcb)  
### Calculation of trace width  
1) The required trace width is calculated using online 
[Trace width calculator](http://circuitcalculator.com/wordpress/?p=25%2F) 

![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/pdb%201.jpg)    

Output:-
Theoretically, we obtained trace width value of 0.532mm (20.9mils)
Practically, in power distribution board we use,   
Default trace width = 1.016mm (40 mils)     
Trace width for 3.3v = 1.016mm (40 mils)      
Trace width for 5v = 2.54mm (100 mils)      
2) The required trace width is calculated using online     
[Trace width calculator](http://circuitcalculator.com/wordpress/?p=25%2F)       
![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/pdb%202.jpg)   
Output:-   
Theoretically, we obtained trace width value of 0.150mm (5.91mils)   
Practically, in power distribution board we use,   
Default trace width = 1.016mm (40 mils)     
Trace width for 3.3v = 1.016mm (40 mils)      
Trace width for 5v = 2.54mm (100 mils)

From the values obtained, theoretically minimum trace width and practically maximum trace is observed. For minimum trace width, when the power is supplied, the voltage drop is more and high amount of heat is generated making the circuit damage. In order to avoid the damage of the circuit, We have preferred bigger trace width because the voltage drop is low and less heat is generated.  
        
### Why pololu voltage regulators are preferred?
* We have used pololu voltage regulators to step down the external battery voltage to 3.3v and 5v.
* More efficient than the linear voltage regulators.
## Telemetry 
* Telemetry (deRFmega128-22A02) module is placed on the PCB. 
* It is used for automatic communication process which can send data about the flight, down to the ground station and sends command to the auto pilot. 
* Jtag is used in telemetry board for programmable interface and 1*4 Socket strip angled is used to connect auto pilot board.   
### Telemetry Dimensions:-
* Board Length – 49.530 mm
* Board Width – 39.370 mm   
**KICAD Files**    
[Telemetry.Pro](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/tele.pro)   
[Telemetry.Sch](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/tele.sch)   
[Telemtry.net](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/telem.net)   
[Telemetry.Kicadpcb](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/telem.kicad_pcb)  
### Calculation of trace width   
The required trace width is calculated using online [Trace width calculator](http://circuitcalculator.com/wordpress/?p=25%2F) 

![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/telemetry.jpg)

Output:-

Theoretically, we obtained trace width value of 0.150mm (5.91mils)

Practically, in telemetry board we use,

Default trace width = 0.254mm (10 mils)  
For Power supply trace width = 0.508mm (20 mils)    

      According to the values, bigger trace width is preferred to avoid damage of the circuit because it produces less heat and low voltage drop.


### Why Power Distribution Board and Telemetry is not placed on microcontroller processing board?   
* Due to less Space
* Easy Understanding 
  

