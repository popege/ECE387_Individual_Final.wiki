The code was created within Arduino 1.8.5 software. 

The two libraries used were the SmartWAV library and the LiquidCrystal library.


The first part of the programming process was utilizing the force sensitive resistor to gain information about the number of steps taken, as well as the average steps-per-minute of the user. The force sensor measures input force in grams, so I wanted to use the code to detect if the user presses on the sensor with a force greater than 600 grams (1.3 pounds) to rule out the chance of any accidental counts. So within the loop, whenever a force greater than 600 is detected, the number of steps taken increments by 2, because the user will wear the force sensor on only one foot and the steps of the other foot need to be accounted for.

The next part was determining the average running pace of the user. This was achieved by using Arduino's built in millis() timer in order to measure the time between sensor presses to get a value in steps per minute between each step taken. However, this value would change rapidly because the time between steps is not going to be similar when a person is running; it will move up or down because most people's pace may change slightly even if they do not realize it. To solve this, I would take the value of steps per minute and continually increment it to the same variable. For example, if the time between two steps showed a steps per minute of 140 and the next step changed the value to 147, the average of those values would be taken for a steps per minute value of 143.5. Within the program, the values for steps per minute between steps would be incremented to the same variable for 60 seconds, and then divided by the number of steps taken in those 60 seconds. This would allow me to analyze the average steps per minute taken by the user over a longer time period to get a general sense of the user's pace. 

Once the average pace had been taken over a 60 second period, the program would then use that data to determine the type of music to be played. The implementation is as follows:

5 > Avg. Pace > 124 --> Play songs in 120bpm folder

125 > Avg. Pace > 134 --> Play songs in 130bpm folder

135 > Avg. Pace > 144 --> Play songs in 140bpm folder

145 > Avg. Pace > 154 --> Play songs in 150bpm folder

Avg. Pace > 154 --> Play songs in 160bpm folder

I decided to play music in the 120bpm category even when the user is taking far less than 120 steps per minute as a possible source of motivation to get the user to move faster to catch up to the beat, as well as take into account the possibility of the user simply slowing down to rest.

In order for the music tempo to change, there must be a change in the average pace. However, a song change from a minuscule change in pace (ex. from 143 to 146) would probably annoy the user who would want to try to maintain a specific pace to enjoy the current song. To solve this, I implemented a conditional statement that would compare the new average pace value to the old value every time the value was updated in the 60 second period. The change in average pace must be greater than or equal to 10 steps per minute in order for the SmartWAV to change the folder from which it is playing music. 
