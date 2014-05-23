1. Got the beaglebone up and working with the LPD8806. (Faster and better :dancers: )

2. Implemented the first cut game logic, for eg. Navigation of the pacman and eventual state of the LEDs

3. Implemented and synchronized threads for the main game loop and for LED updation

4. Optimized the game code by implementing a function in the adammhaile's library ( it can directly talk to the hardware so its a bit fast)

5. Implemented the second player handling i.e. for the other ghost

Issues : 

1. No sound output on BeagleBone Black, need to work on that
2. Very little space left on raspberry pi (need to install scipy library) 
