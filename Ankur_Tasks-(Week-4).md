1. Implemented the data-structure for accessing the LEDs: Json format
   { 
     "1":{"up":"-1","down":"-1","left":"-1","right":"2"}
   }
So, if the LED is at index "1" and at that point if the player pressed left, right , up, down, the next position would be decided on the basis of this json file, which will be loaded at the boot time of the boot.

2. Implemented the Sound functionality in the game.

3. Organized the game code in form of classes.

4. Researched on Beaglebone black, managed to set it up with ubuntu 12.04.4 LTS. Didn't have hardware so couldn't check the LEDs functionality.
 - Make sure it is enabled You should now have two spidev-files in the folder /dev/:  ls -al /dev/spidev1.*
 - You should also be able to see the pingroups: cat /sys/kernel/debug/pinctrl/44e10800.pinmux/pingroups
