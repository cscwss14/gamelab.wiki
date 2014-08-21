* Always check the connections first
SPI0 | DI P9_18 | clk P9_22
common ground = p9_1 or p9_2
* If the python program needs to be restarted
* Prerequisites:  Need any ssh client to connect to the beaglebone over USB
* Connect your usb cable to beaglebone and the other end to the laptop
* ssh to 192.168.7.2  username = ubuntu, password = temppwd
* cd /home/ubuntu/
* and finally execute the shell script ./random_pacman.sh