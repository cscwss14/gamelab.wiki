Game commands and feedbacks are as following:

// in the beginning, leds are off

if  (user presses START button)
*       Turn on all leds(in the same time) 
* 	Wait 2 seconds   
* 	Flash the Pac-man and Ghosts 5 times 
*       Start original pac-man sound (initial state)
        
          
    
 //in the game mode

//pause mode starts

if (user presses Pause button )

	* Stop the game sound stops
*         Make everything stable (no color changes & nothing moves)

and  

if (the user presses start button again after pause)
       *  Start the game state before pause 
*         Start the game sound 

// pause mode ends

//reset mode starts

if ( one of the users presses Reset button and hold it for three seconds )  
 	Start flashing all leds for three seconds or maybe five times
        Turn on all leds(in the same time) 
	Wait 2 seconds  
	Start Flashing the Pac-man and Ghosts 5 times 
        Start original pac-man sound (initial state)

// reset mode ends

//stop mode starts

if ( one of the users presses Stop button and hold it for one seconds )   
     Start Flashing all leds for three seconds or maybe five times
     Turn off all leds (in the same time) 
     Stop game sound

//stop mode ends

if (pac-man wins) in the game mode

    Make all leds yellow from down to top
    Wait 1 second
    Turn off all leds
	
if ( ghost or artificial ghost wins ) in the game mode

    Make all leds red from down to top
    Wait 5 seconds
    Turn off all leds

