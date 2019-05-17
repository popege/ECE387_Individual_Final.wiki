To assemble and wire the device, I recommend that you acquire a breadboard, as it makes the wiring much easier and allows for the components to have a secure place to be mounted. You will need two types of voltages, which are available from the Arduino Uno: 5V and 3.3V.

To wire the force sensitive resistor, you will need a 10k Ohm resistor in series with the connection to ground and to the Analog IO pin, A0. The force sensitive resistor uses a 5V supply.

![](https://github.com/popege/ECE387_Individual_Final/blob/master/FSR_Schematic.JPG?raw=true)


To wire the SmartWAV audio processor, connect the GND and Vcc(3.3V) pins located on the upper left of the device to their respective ground and voltage supply. Note that the SmartWAV only uses a voltage between 1.9 and 3.6 volts, so we must connect it to the 3.3V source on the Arduino Uno, while the LCD display, 10k potentiometer and force sensitive resistor use the 5V source. The TX and RX pins for data transfer are on the upper right side of the SmartWAV, and are connected to digital IO pins 2 and 3 respectively. The RST or reset pin will be connected to digital IO pin 4 on the Arduino. Remember that the SmartWAV can only use a Micro SD/SDHC card, with a maximum supported storage of 32 gigabytes.

![](https://github.com/popege/ECE387_Individual_Final/blob/master/SmartWAV_Schematic.JPG?raw=true)
 