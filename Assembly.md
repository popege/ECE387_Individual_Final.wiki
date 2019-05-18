To assemble and wire the device, I recommend that you acquire a breadboard, as it makes the wiring much easier and allows for the components to have a secure place to be mounted. You will need two types of voltages, which are available from the Arduino Uno: 5V and 3.3V.

To wire the force sensitive resistor, you will need a 10k Ohm resistor in series with the connection to ground and to the Analog IO pin, A0. The force sensitive resistor uses a 5V supply.

![](https://github.com/popege/ECE387_Individual_Final/blob/master/FSR_Schematic.JPG?raw=true)


To wire the SmartWAV audio processor, connect the GND and Vcc(3.3V) pins located on the upper left of the device to their respective ground and voltage supply. Note that the SmartWAV only uses a voltage between 1.9 and 3.6 volts, so we must connect it to the 3.3V source on the Arduino Uno, while the LCD display, 10k potentiometer and force sensitive resistor use the 5V source. The TX and RX pins for data transfer are on the upper right side of the SmartWAV, and are connected to digital IO pins 2 and 3 respectively. The RST or reset pin will be connected to digital IO pin 4 on the Arduino. Remember that the SmartWAV can only use a Micro SD/SDHC card, with a maximum supported storage of 32 gigabytes.

![](https://github.com/popege/ECE387_Individual_Final/blob/master/SmartWAV_Schematic.JPG?raw=true)


To wire the LCD, the pins are labeled 1 through 16 from the left. Pin 1 is Ground and pin 2 is Vcc(5V). Pin 3 is Vo, which will be connected to the signal pin of the 10k potentiometer(the signal pin on the 10K POT should be a lone pin on one side, while the other side will have 2 pins). The potentiometer uses a 5V source, and must be connected to ground as well. Pin 4 is the RS pin, which will go to the digital IO pin 6 on the Arduino. Pin 7 is R/W, which will go to ground, along with Pin 16(cathode). Pin 6 is the E pin, which will go to digital IO pin 7 on the Arduino. Pins 11-14(D4-D7) on the LCD will go to pins 8-11 respectively. Lastly, Pin 15(Anode) will go to a 5V source. 

![](https://github.com/popege/ECE387_Individual_Final/blob/master/LCD_Schematic.JPG?raw=true)


Here is what mine looks like, fully wired. The wires may look messy but they are in the right places. The piece of black tape on the right side of the SmartWAV was just an improvisation to keep some wires from coming out.

![](https://raw.githubusercontent.com/popege/ECE387_Individual_Final/master/IMG_0573.JPG)

![](https://github.com/popege/ECE387_Individual_Final/blob/master/StepTracker_Actual.JPG?raw=true)
 