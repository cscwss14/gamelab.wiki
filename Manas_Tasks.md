1. Identifying the working of Raspberry_pi by watching youtube videos and blogs along with the official website for the Raspberry_pi.
2. Identifying the various pins and their functionalities and how they can be used for the project.
3. Identifying various possible Input devices for the Raspberry_pi which can be used as game controllers
4. Looking at youtube videos where users have explained various input sources such as joysticks, game consoles, specialized sensors and integrating them with a display device.
5. My work now is to find out whether a Gyroscope and accelerometer can be used with raspberry_pi along while being with a smartphone.
6. Whether we need to use wifi networks and a web server to use the input devices.
7. Making myself proficient with python and going through the libraries and sample codes for implementing the game.
8. Understanding the working of the GPIO pins and LPD8806 .
9. Coming with a design idea of connecting and positioning the LED lights for the game.

## My views and findings:

* A sample demo explaining how LED lights can be controlled over the WiFi network using the Smartphone
   https://www.youtube.com/watch?v=n6u-H1sza-w

* Enabling and reading values from a gyroscope and an accelerometer
http://ozzmaker.com/2013/04/29/guide-to-interfacing-a-gyro-and-accelerometer-with-a-raspberry-pi/

The link i have shared is a sample implementation to show that a gyroscope and an accelerometer can be implemented even without using a smartphone but by using specialized chips meant to be used for gyroscopes and accelerometers.
They have used a MinIMU-9 v2 Gyro, Accelerometer, and Compass which uses a L3GD20 3-axis gyroscope and a LSM303DLHC 3-axis accelerometer and 3-axis magnetometer.

* Another example of using a gyroscope and accelerometer but with specialized sensors.
 (MinIMU-9 v2 Gyro, Accelerometer, and Compass (L3GD20 and LSM303DLHC))

http://ozzmaker.com/2013/04/18/success-with-a-balancing-robot-using-a-raspberry-pi/

* The below video shows a robot car that can be controlled by the gyroscope and the accelerometer of an iphone and made to connect via a pendrive sized access point (Tp-link) in this case.
The raspberry_pi is mounted on the car with the access point connected to the USB port which can be configured very easily and another computer where a python code executes can be connected using this wifi source.
https://www.youtube.com/watch?v=a6_O2T5SPBQ

But it requires a servo controller board which is a specialized device.
http://electronics.chroma.se/rpisb.php

* There is an android app called PhoneGap which sends gyroscope data to Raspberry Pi through websocket.
Node.js with socket.io module

* For the prebuilt modules of raspberry_pi, XBMC supports a remote control feature that can be controlled using an android phone. The XBMC module needs to be installed on the Raspberry_pi and the corresponding app on the smartphone and then the media can be controlled using the smartphone.
Similarly, here we can just use this remote control feature to control the LEDs.
https://www.youtube.com/watch?v=WrACZN6qoDw

* There are other options available where Python and an application needs to be installed on the phone to use the data from the gyroscope and accelerometer sensors of the Android phone.

http://raspberrypi.stackexchange.com/questions/7838/using-android-phones-sensors-on-raspberry-pi

* Another option is to use NetIo which lets users to make custom remote controls .
http://netio.davideickhoff.de/

But this again requires the application to be installed on the phone!!!.

* Another way is to access the Android phone using HTML 5
http://martinsant.net/?page_id=479
http://www.pololu.com/blog/98/raspberry-pi-real-time-control-via-android-html5
But this requires accessing the raspberry_pi interface via the web browser on the phone and connecting to a website. 

## Conclusion: 
### Advantages:
1. Everyone nowadays has a smartphone and is well acquainted with it. So, using it as an input device won´t pose much of a problem to the users.
2. The Gyroscope and the accelerometer can be easily used and adds to the fun factor while playing multiplayer snake games.

### Disadvantages:
1. On searching the internet, most developers have been using separate Chips and IC boards which are specially made for their purpose like for controlling robots and thus an additional hardware would be required to be mounted on Raspberry_pi to be used in such way.
2. A separate WiFi network needs to be created for accessing the Raspberry_pi device with a smartphone which means setting up a WiFi access point on the Raspberry_pi along with a webserver running on the Raspberry_pi module.
3. For using the smartphone as a remote control, either the users have to access a webpage via web address after connecting to the Wifi or they have to install a dedicated application (to be downloaded from Play Store) which again needs to be configured.
4. There is an implementation of HTML 5 available on the internet for using the smartphone as a remote but it is limited to accessing buttons on a webpage. There is no specific implementation for using it with other apps and functionalities of sensors of the phone.
5. Many people would hesitate playing the game after going through  a hassle. Also for naive users it would be a challenge to connect to WiFi , install dedicated apps or connect to a webserver.

https://www.dropbox.com/s/8fufk1yo54jspot/pygame.zip