Research on Beaglebone black

Currently using ubuntu 12.04 LTS and booting from the micro-SD card.

Steps to boot from micro-SD.

1. press the small black push-button just next to usb-port and connect the power source. 
2. keep it pressed until you see the few LEDs blinking and the release.
3. The username and password for ubuntu 12.04- "ubuntu":"ubuntu"

4. To work with SPI-inputs, we need to enable one of the two SPI-buses in BeagleBone black.
5. Each bus has two ports, so total number of devices which can be used are as follows:

   SPI0 : /dev/spidev1.0 , /dev/spidev1.1
  
   SPI1 : /dev/spidev2.0 , /dev/spidev2.1

NOTE: **SPI1 uses one of the pins for HDMI so it has a different process**

Now beaglebone black uses the concept of "overlay trees" which means you can define the pins you plan to use according to your requirements.  For detailed steps see here : [Enable  SPI0 and SPI1](http://elinux.org/BeagleBone_Black_Enable_SPIDEV)

To test if the spidev is working properly we can run a loop-back test
For /dev/spidev1.0 : Short the pins p.18 and p.21 on P9 and you will see the results as expected in the above link.







   