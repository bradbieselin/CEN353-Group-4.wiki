The Simon Says game was first designed on TinkerCad. By following the project instructions, we figured out how to create a circuit that includes 3 different colored LED lights, 3 pushbuttons (one for each LED), and a piezo buzzer that plays a unique sound for each LED. From here, we designed the code. 

The code includes two arrays. The first array is used to hold the randomized sequence which chooses the combination of LEDs to follow. The second array is used to hold the users input (pushbutton input). The code is setup by first creating the input pins and outputs pins for the Arduino. We also initialize the states of the LEDs to be low. 

The game is then started using a loop which contains three functions. The first function "randomize" randomizes the sequences of the LEDs. The second function "play" displays the randomized sequence by flashing the LEDs. The third function "readInput" checks the buttons that the user presses to see if it matches the LEDs that were displayed in the correct order.

Within the "play" function, we assigned each LED its own buzzer tone. The function also reads through the array for a number of LEDs to light up equal to the level of the game the user is on. We created a delay so that the light flashes for one second and plays the sound for one second. There is then a .2 second delay between each LED that flashes. 

Within the "readInput" function, we use a loop to read the user input for a number equal to the game level. We used a flag as a variable that will be set to 1 if a button has been pressed. The loop runs whenever the flag is 0. When a button is pressed, the LED state for that button is set to HIGH, the user input array is set, the flag is set to 1, turns on the buzzer for one second, turns off the buzzer, and then checks if the user input was correct or incorrect. Depending on if the input was correct or incorrect, the program will move to the corresponding function.

The "randomize" functions create a random array that starts at 1 and continues until it reaches 20. This represents the levels in the game, with the win condition being turn 20. Each element of the array is randomly assigned to one of the three LED pins. 

The last two functions of the program are "wrong" and "correct" functions.

The "wrong" function is run when the user input is wrong. After .5 seconds, a low tone is played and all 3 LEDs light up at the same time. after .5 seconds, the buzzer turns off and the 3 LEDs turn off. The level is then reset back to 1 and the game starts over.

The "correct" function is run when the user input is correct. After a .5 second delay, the level is incremented by 1 to move up to the next level and the program is run again. This runs until level 20 is reached.

For our code we assigned pushbutton inputs to pins A0, A1, and A2, LED outputs to pins 11, 12, and 13, and the piezo buzzer output to pin 9 of the Arduino. This can be changed to any combination of pins you choose. However the code will need to be adjusted accordingly and you will have to wire the circuit differently to match your pin choices. 

![](https://u.teknik.io/k7zPc.JPG)