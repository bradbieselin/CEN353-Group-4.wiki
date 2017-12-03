The Simon Says game was first designed on TinkerCad. By following the project instructions, we figured out how to create a circuit that includes 3 different colored LED lights, 3 pushbuttons (one for each LED), and a piezo buzzer that plays a unique sound for each LED. From here, we designed the code. 

The code includes two arrays. The first array is used to hold the randomized sequence which chooses the combination of LEDs to follow. The second array is used to hold the users input (pushbutton input). The code is setup by first creating the input pins and outputs pins for the Arduino. We also initialize the states of the LEDs to be low. 

The game is then started using a loop which contains three functions. The first function "randomize" randomizes the sequences of the LEDs. The second function "play" displays the randomized sequence by flashing the LEDs. The third function "readInput" checks the buttons that the user presses to see if it matches the LEDs that were displayed in the correct order.

Within the "play" function, we assigned each LED its own buzzer tone. The function also reads through the array for a number of LEDs to light up equal to the level of the game the user is on. We created a delay so that the light flashes for one second and plays the sound for one second. There is then a .2 second delay between each LED that flashes. 

Within the "readInput" function, we use a loop to read the user input for a number equal to the game level. We used a flag as a variable that will be set to 1 if a button has been pressed. 