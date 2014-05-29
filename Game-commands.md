Game commands and feedbacks are as following:

// in the beginning, leds are off

if  (user presses START button)

	all leds  turn on (in the same time) ;
	wait 2 seconds  
	then the Pac-man and Ghosts start to flash 5 times 
     then original pac-man sound (initial state)  starts
    
 //in the game mode
//pause mode starts

if (user presses Pause button (the other button close to the start) )

	the game sound stops and everything stays stable (no color changes & nothing moves).

and  if (the user presses start button)
the game state before pause will start + the game sound starts

// pause mode ends
//reset mode starts

if ( one of the users presses Reset button and hold it for three seconds ) //  
 	all leds start flashing for three seconds or maybe five times
     all leds  turn on (in the same time) ;
	wait 2 seconds  
	then the Pac-man and Ghosts start to flash 5 times 
     then original pac-man sound (initial state)  starts

// reset mode ends

//stop mode starts

if ( one of the users presses  Stop button and hold it for one seconds ) //  
     all leds start flashing for three seconds or maybe five times
     then all leds  turn off (in the same time) ;
     then game sound  stops

//stop mode ends

	if (pac-man wins) in the game mode

		all leds turn yellow, from down to top

		wait 1 second

		 turn off all leds
	
	if ( ghost or artificial ghost wins ) in the game mode

		all leds turn red, from down to top

		wait 5 seconds

		turn off all leds

