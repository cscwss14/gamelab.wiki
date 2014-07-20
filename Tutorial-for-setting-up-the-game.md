### Setting up the project on BeagleBone Black

1. Installing ubuntu on beaglebone black:[Download ubuntu from here](https://rcn-ee.net/deb/flasher/saucy/) and  [Install ubuntu on beaglebone black](http://derekmolloy.ie/write-a-new-image-to-the-beaglebone-black/) and [from here](http://elinux.org/Beagleboard:Ubuntu_On_BeagleBone_Black)
2.Once ubuntu is installed, reboot your machine and connect it to your computer using a usb-cable. You can use "192.168.7.2" to ssh to your machine over the usb itself. **username = ubuntu, password = temppwd**

3. After this we need to update the device overlay. There are two set of SPI pins available in beaglebone- SPI0, SPI1. If you plan to use SPI1, you can't use your HDMI anymore, since some of the pins are reformatted.
Here is a link how to update the device overlay, so as to use SPIs. (I prefer SPI0)

       Use this file as the "BB-SPI0-01-00A0.dts" as mentioned in the below link
    *  [Device Tree Overlay for SPI0](https://raw.githubusercontent.com/adafruit/adafruit-beaglebone-io-python/master/overlays/ADAFRUIT-SPI0-00A0.dts)
    * [Device Tree Overlay for SPI1](https://raw.githubusercontent.com/adafruit/adafruit-beaglebone-io-python/master/overlays/ADAFRUIT-SPI1-00A0.dts)
    * Now proceed as following : [Enable SPI on BeagleBone Black](http://elinux.org/BeagleBone_Black_Enable_SPIDEV#SPI0)
    * In case you face issues with the Device tree Compilation (dtc) use these set of commands

     `wget -c https://raw.githubusercontent.com/RobertCNelson/tools/master/pkgs/dtc.sh`

     `chmod +x dtc.sh`

     `./dtc.sh`
    * To check if the SPI has been enabled or not, check for this `sudo ls /dev/spi*`. This will give outputs     like /dev/spidev1.0 , /dev/spidev1.1. This means that you have two ports enabled. I would recommend working forward with `/dev/spidev1.0`.
    * To test if the spidev is working properly we can run a loop-back test For /dev/spidev1.0 : 
Short the pins p.18 and p.21 on P9 and you will see the results as expected in [this link](https://github.com/BillTompkins/pi-spiexpansion/wiki/Python-spidev-setup).
 * PORT  |  CS0    | DO     | DI      | SCLK
 * SPI0  |  P9_17  | P9_21  | P9_18   | P9_22
 * SPI1  |  P9_28  | P9_29  | P9_30   | P9_31

4. After compiling device tree overlay and following the steps properly from (3.) install py-spidev  
    `sudo apt-get install python-dev`

    `mkdir py-spidev`

    `cd py-spidev`

    `wget https://raw.github.com/doceme/py-spidev/master/setup.py`

    `wget https://raw.github.com/doceme/py-spidev/master/spidev_module.c`

    `sudo python setup.py install`
5. Now install python pygame and networkx and alsa-mixer for audio output 
    * `sudo apt-get install python-pygame`
    * `sudo apt-get install python-networkx`
    * `sudo apt-get install alsa-base alsa-utils`
    * [setting up audio on beagle bone black](http://andicelabs.com/2014/03/usb-audio-beaglebone/)
6. If you followed the above steps properly, your environment has been set up. After this you can test your LPD8806 with the beaglebone. Download this repo from github 
    * `git clone git@github.com:adammhaile/RPi-LPD8806.git`  Follow the instructions given on this page and you should be able see the animations working on your LPD8806 through beaglebone black
7. Now simply checkout the game code from here 
    * `git clone git@github.com:cscwss14/gamelabBBB.git`
8. In the directory "gamelab" execute  `sudo python game.py` while your LPD8806 connected to your device and thus you will see the game begins.
9. `sudo python game.py -d` will execute the desktop version of the game. For this follow these steps
    * Install xming [xming installer](http://sourceforge.net/projects/xming/)
    * Install putty : [install putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html)
    * Execute Xming server and execute putty
    * Go to putty > Connection > SSH > X11 , enable X11 forwarding, and in "x display location" write this : `localhost:0`
    * Click on the "Session" tab now and enter 192.168.7.2 to ssh into your beaglebone. 
    * Navigate to your "gamelab" directory and now execute `sudo python game.py -d` which will run the desktop version of the game.
   