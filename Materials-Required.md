In order to implement this device, there are 4 main pieces needed: a micro controller, a way to track steps, a way to display information, and a way to store and play music. 

For the micro controller, I used an Arduino Uno. However, almost all forms of the Arduino controllers could be used for this project. You can find this on [Amazon for $12.](https://www.amazon.com/Elegoo-EL-CB-001-ATmega328P-ATMEGA16U2-Arduino/dp/B01EWOE0UU/ref=sr_1_3?keywords=Arduino+uno&qid=1558026552&s=gateway&sr=8-3)
![](https://cdn.shopify.com/s/files/1/0174/1800/products/a000073_front_1_93d36068-b342-4564-8cca-ae2feef26891_1024x1024.jpg?v=1530371789)


 

In order to track the steps taken by the user, I used a pressure sensitive resistor, which was placed on the bottom of the shoe or in the shoe under the foot. The sensor allows you to detect physical pressure, squeezing, and weight applied to it. In addition, it acts as a resistor that changes value depending on how much it is pressed. The sensor is at around 100,000 Ohms of resistance when not being pressed, but can go down to as low as 500 Ohms when a force of 10,000 grams (22 pounds) is applied to it. You can find one on [Amazon for $7. ](https://www.amazon.com/SENSING-RESISTOR-CIRCLE-1oz-22LB-FLEXIBLE/dp/B00B887CLS/ref=sr_1_4?crid=1P3XV1MPANU5Q&keywords=force+sensitive+resistor&qid=1558027480&s=gateway&sprefix=force+sens%2Caps%2C143&sr=8-4)
![](https://cdn.sparkfun.com//assets/parts/2/9/6/7/09375-1.jpg)


In order to display the information I want (number of steps taken total as well as average pace per minute) I used a 16x2 LCD display. It's on [Amazon for $6.](https://www.amazon.com/Arducam-Display-Controller-Character-Backlight/dp/B019D9TYMI/ref=sr_1_7?keywords=16x2+lcd&qid=1558027952&s=gateway&sr=8-7) While you will also need a potentiometer to vary the voltage sent to the display from the micro controller, its price is negligible.
![](https://5.imimg.com/data5/MU/MN/MY-25117786/16x2-lcd-display-green-500x500.jpg)

In addition, the most important device needed to implement this design is the Audio device. For this I implemented the SmartWAV Audio Processor from Vizic Technologies. This device has two modes: serial and standalone mode. Within serial mode, The user can upload code to the device for commands. However, standalone mode allows the user to have direct control over some useful inputs using pushbuttons like skip track, rewind, volume up, volume down, and pause/play. This device utilizes a processor that takes data from the MicroSDHC card bay and feeds it via wave files to the onboard 3.5mm audio jack. This can be found on Vizic Technologies' [website for $25.](https://www.vizictechnologies.com/product-page/smartwav-audio-processor)

![](https://static.wixstatic.com/media/f7ab2a_61f727975faeea8b447e3875de293c88.jpg/v1/fill/w_629,h_668,al_c,q_85/f7ab2a_61f727975faeea8b447e3875de293c88.jpg)

Lastly, you'll need some headphones if you want to listen to music. In this case, any pair of earphones or headphones that are compatible with a 3.5mm audio jack are usable.