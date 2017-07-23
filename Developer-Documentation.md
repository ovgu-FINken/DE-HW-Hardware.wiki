### List of Requirements
The Micro controller should provide  more peripherals for connecting devices like sonar sensor,optical flow sensor,IR Distance sensor,Auto Pilot board.The micro controller should be able to flash Led's.
The micro controller should drive the motor control  for quad-copter. Micro controller should support the complex software implementation.It should be operational at 3.3V.
The Board design should fit into the layout provided.
### Board Design
According to the Frame layout of the copter we designed Micro controller processing board, Power distribution board,Telemetry board.
These boards are placed in the order such that 
Micro controller board is placed on the top of the layout.
Telemetry board is placed under the Micro controller board.
The Power distribution board is placed at the bottom of the layout.   

       The shape of the micro controller board is bigger ( measurements as mentioned above) compared to the power distribution board and telemetry. We have chosen such specified measurement board in order to fit all the components on the board. In order to avoid complexity and to minimize the size of the microcontroller board, we designed the telemetry board separately. 
****
# **Microcontroller Processing Board**
## Dimensions    
The Current Micro controller processing Board Dimensions   
* Board length = 60.000 mm  
* Board width = 45.000 mm   
Distance between the holes on  Micro controller processing board   
* length =26.56  mm  
* Width  =26.60 mm   
**KICAD Files**  
[Extension Board .Pro](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/extensionBoard.pro)   
[Extension Board .Sch](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/extensionBoard.sch)   
[Extension Board .net](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/extensionBoard.net)   
[Extension Board .Kicadpcb](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/extensionBoard.kicad_pcb)   
## STM32F44RET6   
**Factors for selecting Micro controllers**   
* Economically available with wide range of features
* The complex software is easily implemented.
* Provides massive set of interfaces like I2C,UART,SPI  through which we can connect devices like sonar sensor,optical flow sensor,IR Distance sensor, Auto Pilot board.
* Consumes low power providing high performance    
* Low cost (less than 10$)    
        This Micro controller works with the voltage supply of 3.3V. It is responsible for undertaking both control and communication procedure of the quadcopter by combining the implementation of independent components. 

### Why Internal Clock?
We opted for internal clock because if we use external clock then it has the following conditions 
* The oscillator frequency only ranges between 4 MHz to 26 MHz.
* Need for  one Resistor , two Capacitors and a crystal to design.
* Need more efforts to connect near to the Micro controller.

***
## Interfaces of  Micro controller. 
## I2C
We used I2C interface for connecting Sonar sensor and Optical flow sensor.       
Because, I2C offers better support for communication with on-board devices that are accessed on an occasional basis.The software implementation of  I2C interface  can  be fairly trivially implemented. By default the interface select's Fast mode communication. Since, Sonar and optical sensor are devices that are occasionally accessed and requires better data transmission we have connected those devices to I2C interface. 
For efficient working of I2C we connected the pullup resistors.    
**Pullup Resistor Value calculation**
> Rpmin=((Vcc- Volmax)/Iol)    
> Vcc= Input Voltage;Vol= Lowlevel output ;Iol=Induced current sink   
> Vcc= 5V; Vol= 0.4V; Iol=3mA (Values from datasheet)    
> Rpmin=1533Ohms   
The minimum resistor value should be 1533ohms.    
> Rpmax=tr/(0.8473*Cb)      
> tr=Rise time of both SDA and SCL signals    
> Cb=Capacitive load for each bus line     
tr value should be taken from data sheet.Cb is the total bus capacitance. Bus capacitance can be calculated from PCB trace lengths and pin capacitance.It is quite complicated to estimate and calculate Cb.we just assumed that we can take Value greater than Rpmin (due to burnout issues) but it should provide a safe maximum-resistance value.So we thought 2k ohms resistor is best and opted it.
If the selected  resistor value is too high, the line may not rise to a logical high before it is next pulled low. This is an important design consideration.The resistor which we select has to  satisfy the trade-off between Speed and power.In order to eliminate a higher speed because of smaller RC delay, and a larger lower power consumption and design considerations we selected 2k ohms resistor.   
## USART/UART
   ###   
We used USART1 for connecting IR Distance Sensor.Because,IR Distance sensor works better with serial communication. USART can do all of the serial communication during high and low power mode. USART interface has ability to generate clocked data.The data can be serially transferred so we connected IR Distance sensor to USART1.        
We used  UART4 for  connecting Autopilot board.Because,Autopilot board should be able to communicate during low speed. Since, UART peripheral can handle low speed communications and generates data clock internally to the microcontroller. So, we connected Auto pilot to UART4.
## SPI   
We used SPI1 for connecting Ranging Sensor.Because, SPI interface can transfer  data at higher speed between the chips on board and it is  unidirectional through which significant margin for delays and mismatches in speed are eliminated which helps in the better working of the Ranging sensor without any delays.
 
## BOOT
BOOT pin used for boot loading purpose.It is used to Flash the main memory and System memory.BOOT0 and BOOT1 are connected to VDD via 10K Resistor in order to never leave them floating.In order to be high via jumper BOOT0and BOOT1 are connected to ground via 10K resistors.
## Debug management
JTAG connector is used   for programming and debugging Micro controller ,Telemetry boards. JTAG connection uses 3.3v . It connects the host and application on board.
## NRST
In order to  reset and/or initialize the system we use the NRST pin. NRST connection includes a 100nF capacitor to ground.The external capacitor on NRST placed as close as possible to the device in order to prevent damage of the pin. NRST pin is connected to a permanent pull-up resistor of 10K ohms.This resistor pulls the input to a logical HIGH. If the pin was disconnected, it would float and the values would be unreliable. If it is connected to VDD directly, then a  pushed down button would cause a short circuit between VDD and GND and is likely to damage pin so we used 10k ohms  resistors in both the user switch and reset switch.
## Voltage Regulator:   
 The voltage regulator converts 5V Input to 3.3V output and supplies it to Micro controller.This Voltage regulator is selected because it  provides specific output using only 1.0uF capacitors and features over-current limit and over-temperature shut down which makes safe and effective working of the micro controller.

***
## Power Supply Scheme of [STM32F446RET6](http://www.st.com/content/ccc/resource/technical/document/datasheet/65/cb/75/50/53/d6/48/24/DM00141306.pdf/files/DM00141306.pdf/jcr:content/translations/en.DM00141306.pdf)
VDD ,VDDA pins are connected to 3.3V and VSS and VSSA pins are connected to  GND.VDDA and VSSA is connected to VDD and VSS, respectively.Each power supply pair (VDD/VSS, VDDA/VSSA...) is  decoupled with 100nF filtering ceramic capacitors.A polarised capacitor of 4.7uF is connected between VDD and GND.To ensure good operation of the device we  placed these capacitors as close as possible or below, the appropriate pins on the underside of the PCB.If we do not use these capacitors it may cause incorrect operation of the device.Since the voltage regulator is enabled, VCAP1 pin is connected to  1*4.7 μF Ceramic capacitor.   



## LED
RED and GREEN Leds are used.These different colours are choosed in order to identitfy the difference.Out of which one Led indicate the power supply to the board and the other Led indicate the working of the board .Red and green leds are easily available and  the Voltage drop in the circuit also low for these Leds. WS2812B LEDs are to be connected as per the requirement of the project. It internal includes intelligent digital port data latch and signal reshaping amplification drive circuit.   
In order to limit the current in the LED to a safe value we use resistors.      
Their resistor value for LED is estimated using the formula    
> R=((Vs-Vf)/I) ohms   
> R=Resistance to be calculated    
> i = LED forward current in Amps  
> Vf = LED forward voltage drop in Volts   
> Vs = supply voltage (All values from Data sheet)   
   
**Test Condition 1** 
1) Inputs:- i = 20mA; Vf =2V; Vs =5;
Output:- R= 150ohms
2) Inputs:- i = 20mA; Vf =2V; Vs =3.3V;
Output:- R ~ 68ohms   
**Test Condition 2** 
1) Inputs:- i = 10mA; Vf =2V; Vs =5;
Output:- R=300ohms
2) Inputs:- i = 10mA; Vf =2V; Vs =3.3V;
Output:- R ~150ohms   
When we use resistor of 150Ohms and 68Ohms the leds are more brighter.To maintain the normal brightness we used resistors 300ohms and 150ohms resistors for 5V and 3.3V supply  respectively. 




## Connectors:    
Different types of connectors are used to connect the Interfaces and devices.
 1 * 4 female right angle connector is used to connect the devices to  UART and I2C . 1 * 3 female right angle connector is used to connect devices to ADC, RGB and power. When we use angled connectors we can connect easily. Complexity for connecting can be eliminated. Since we have to place three boards on the copter the wiring becomes more complex so by using these angled connector we can reduce complexity to some extent.
### Calculation of trace width: 
For any given trace on a PCB there is a maximum amount of current it can handle before failure. Here we are using 1 Amp current. Passing large currents through a trace will cause it to dissipate heat, and given enough current (and time) the trace will be destroyed by either burning or by breaking the trace.  All traces will have resistance and it is important to consider this when selecting widths. Knowing the resistance of a trace and the maximum current that will be passed through, will help which width to use.

Calculating the resistance of a trace is not trivial and can involve a lot of work. But there are many trace width calculators available online that will help to guide the choice of trace width when considering ampere capacity.


The required trace width is calculated using [Trace width calculator](http://circuitcalculator.com/wordpress/?p=25%2F)


![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/PCB.jpg)
 
Theoretically, we obtained trace width value of 0.150mm (5.91mils)

Practically, in extension.kicad_PCB board we use,

Default trace width = 0.20mm (7.87mils)  
For power supply trace width= 0.254mm (10mils)    
        Default trace width and power supply trace width provides adequate resitivity and gives low voltage drop in order to maintain efficiency at room temperature.   
        If we use a thin trace width, then trace is likely to damage because of excess heat. If we use a thick trace width, high voltage drop is obtained when the power supply is given and hence it does not work properly. 
        


# **Power distribution board**
* PDB distributes power throughout the quadcopter. Here, in PDB we are using two step down pololu voltage regulators in order to step down the voltages to 3.3V and 5v respectively to provide power supply to all the components in the microcontroller and telemetry board. We also use 6 ( 1*4) female right angled pins which can be connected to ensure the required power supply to the components. 
PDB specifications:-
* Board Length - 50.800mm
* Board Width - 30.400mm
* Number of female header pins:- 6( 1 * 4), 1(1 * 2) and 4 GND pads.
* Pololu Voltage regulators ( step-down)   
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


### Why pololu voltage regulators are preferred?
* Pololu is a step down voltage regulator.
* They are switching regulators (also called switched-mode power supplies (SMPS) or DC-to-DC converters) with typical efficiencies between 80% and 93%, which is much more efficient than linear voltage regulators, especially when the difference between the input and output voltage is large.
* These regulators have a power-save mode that activates at light loads and a low quiescent (no load) current draw, which make them well suited for applications that are run from a battery. 
* The regulators feature short-circuit/over-current protection, and thermal shutdown helps prevent damage from overheating.   

# Telemetry 
Telemetry (deRFmega128-22A02) is used for automatic communication process which can send data about the flight, down to the ground station and sends command to the autopilot. Jtag is used in telemetry board for programmable interface and 1*4 Socket strip angled is used to connect Auto-pilot board.   
Telemetry Dimensions:-
* Board Length – 49.530 mm
* Board Width – 39.370 mm   
**KICAD Files**    
[Telemetry.Pro](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/tele.pro)   
[Telemetry.Sch](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/tele.sch)   
[Telemtry.net](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/telem.net)   
[Telemetry.Kicadpcb](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/telem.kicad_pcb)  
### Calculation of trace width   
The required trace width is calculated using online 


[Trace width calculator](http://circuitcalculator.com/wordpress/?p=25%2F) 

![](https://github.com/ovgu-FINken/DE-HW-Hardware/blob/master/telemetry.jpg)

Output:-

Theoretically, we obtained trace width value of 0.150mm (5.91mils)

Practically, in telemetry board we use,

Default trace width = 0.254mm (10 mils)  
For Power supply trace width = 0.508mm (20 mils)    


### Why Power Distribution Board and Telemetry is not placed on microcontroller processing board?   
* Due to less Space
* Easy Understanding 
  

