## Fourth Week:
________________________________________________________________________________________
Identifying the power issue of LED

* A full Meter LED use nearly 2Amps, There are 32 LED / meter.So, 5V 2 Amp Power Source is enough for 1 meter LED.

* In a single roll We have 5 meter LED.So, We need 5V 10Amp power source for only 1 roll of 5 meter LEDs(160 pixels total)

**Based on the specifications of the RGB LED strip, we have: 

    20 mA / LED 
    60 mA / RGB LED (3 LEDs * 20 mA)
    60 mA * 160 RGB LEDs = 9600 mA total for the display with all RGB LEDs at full brightness, which amounts to 9.6 Amps

> To determine the required Wattage, apply this formula: W = V x A, which gives us 5v * 9.6 Amps = 48 Watts

Supported URL:
* DataSheet LPD8806 LED:[https://app.box.com/s/yl02h4brvhqt935e0usg](https://app.box.com/s/yl02h4brvhqt935e0usg)
* The adafruit tutorial of powering the LED- https://learn.adafruit.com/digital-led-strip/powering
* Canonical LED Power Consumption- http://forums.adafruit.com/viewtopic.php?f=47&t=24275&start=0
* More: http://www.knutsel.org/tag/lpd8806/
____________________________________________________________________________________________________________

## Third Week:
________________________________________________________________________________________
* Speed up the RGB Strip software by modifying the ledstrip.py. We can change the SPI speed up to 32 MHz. But at 32MHz the LED behave kinda abnormally. So we change the SPI speed to 16MHz.
* Setup Python spidev.([https://github.com/BillTompkins/pi-spiexpansion/wiki/Python-spidev-setup](https://github.com/BillTompkins/pi-spiexpansion/wiki/Python-spidev-setup))
* Explored various API's in Adamhaile Library. (https://github.com/adammhaile/RPi-LPD8806.git) 

## First & Second Week:
________________________________________________________________________________________
* Learned about the capabilities of Raspberry Pi and LPD8806 LED Strips.
* Explore the fundamentals of Raspberry Pi (http://www.raspberrypi.org/)
* Getting Familiar with the DigitalLEDStrip (http://www.ladyada.net/wiki/tutorials/products/digitalrgbledstrip/index.html)
* Learn about the capabilities of BeagleBoard (http://beagleboard.org/Products/BeagleBone+Black)
* Learning Python using Pygame (http://www.pygame.org/tags/pygame)
 