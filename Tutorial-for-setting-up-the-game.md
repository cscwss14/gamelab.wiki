### Setting up the project on BeagleBone Black

1. Installing ubuntu on beaglebone black: [Install ubuntu on beaglebone black](http://derekmolloy.ie/write-a-new-image-to-the-beaglebone-black/)
2. Preferably use ubuntu 13.10, as it is tested and works perfectly. Once ubuntu is installed, reboot your machine and connect it to your computer using a usb-cable. You can use "192.168.7.2" to ssh to your machine over the usb itself.
username = ubuntu, password = temppwd
3. After this we need to update the device overlay. There are two set of SPI pins available in beaglebone- SPI0, SPI1. If you plan to use SPI1, you can't use your HDMI anymore, since some of the pins are reformatted.
Here is a link how to update the device overlay, so as to use SPIs.
    *  [Device Tree Overlay for SPI0](https://raw.githubusercontent.com/adafruit/adafruit-beaglebone-io-python/master/overlays/ADAFRUIT-SPI0-00A0.dts)
    * [Device Tree Overlay for SPI1](https://raw.githubusercontent.com/adafruit/adafruit-beaglebone-io-python/master/overlays/ADAFRUIT-SPI1-00A0.dts)
    * Now proceed as following : [Enable SPI on BeagleBone Black](http://elinux.org/BeagleBone_Black_Enable_SPIDEV#Enabling_SPIDEV_with_Cape_Manager)
    * In case you face issues with the Device tree Compilation (dtc) use these set of commands

     `wget -c https://raw.githubusercontent.com/RobertCNelson/tools/master/pkgs/dtc.sh`

     `chmod +x dtc.sh`

     `./dtc.sh`

4. After compiling device tree overlay and following the steps properly from (3.) install py-spidev  
    `sudo apt-get install python-dev`

    `mkdir py-spidev`

    `cd py-spidev`

    `wget https://raw.github.com/doceme/py-spidev/master/setup.py`

    `wget https://raw.github.com/doceme/py-spidev/master/spidev_module.c`

    `sudo python setup.py install`
   