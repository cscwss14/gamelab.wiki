# Kinect
My task for this week was to write if it is possible to use Kinect as an input method with Raspberry Pi and/or Beagle Board. Kinect is a motion sensing input device that we can use in our project to create a direct interaction between user and the game. Our idea that we discussed was to track the skeleton of the users and to detect some special movements of them to interact with the game. Kinect tracks skeleton by capturing scene's depth information. This means that Kinect can detect the scene 3D. That is a very positive side of Kinect to be chosen for our project. To track skeleton in Windows is easy because there is a library for it to use. For linux that library cannot be used but there are other ways to make kinect work and also do skeleton tracking. But it is more challenging because first, it is necessary for us to make Kinect work in Linux and second, we need to make a configuration for using a library for skeleton tracking. One of these libraries to track skeleton is OpenNI.[Skeleton Tracking Tutorial with OpenNI](http://learning.codasign.com/index.php?title=Skeleton_Tracking_with_the_Kinect)

So now for first option, what we know is:
-We must configure Kinect on RaspberryPi/BeagleBoard
-We must find a way to use the skeleton tracking and also configure that.

There is another way to use Kinect in our project:
-If we can make a connection between a Windows machine and RaspberryPi/BeagleBoard; we can simply use Kinect Windows libraries to track skeleton and send the directions that user choose to our RaspberryPi/BeagleBoard. This can be done by XML-RPC.
----------------------------------
I googled about the first option and found some websites that gives information about how to set up Kinect in RaspberryPi/BeagleBoard. Also I found in some of them that it is possible to use OpenNI and there are also instructions to use that. 

Here is what I found:
1-[A tutorial for making Kinect work with Raspberry Pi. (without skeleton tracking)](http://www.raspihub.com/go/ea15a223216ecd325587d9fb4a26f6472ae71d078a779f470d89d2c210a63b43)

2-[A tutorial about configuring Kinect and OpenNI on Beagle Board](http://www.kinecthesia.com/2011/04/getting-kinect-to-play-nice-with.html?m=1)

3-[A full guide for installing Kinect on Ubuntu with NITE.](http://davetaz-blog.blogspot.fr/2011/03/installing-kinect-on-ubuntu-full-guide.html?m=1)

4-[A very detailed step-by-step description of Kinect with BeagleBoard and NITE with all problems that they had.](http://speculatrix.tumblr.com/post/23043561344/kinect-on-the-beagleboard-and-ubuntu)

5-[A video of Kinect with BeagleBoard working.](https://www.youtube.com/watch?v=fMptC2BpZeQ&feature=youtu.be)

6-[How to use kinect and skeleton tracking in gentoo.](http://www.keyboardmods.com/2010/12/howto-kinect-openninite-skeleton.html?m=1)

7-[Another very detailed tutorial of how to use OpenNI on BeagleBoard](http://youngindiafellowship.academia.edu/JatinSharma/Posts/323707/OpenNI_on_Beagle_Board-XM)

8-[Another RaspberryPi and Kinect tutorial that also gives a clue about how to skeleton track.](http://thefuturenowblog.tumblr.com/post/38664668060/hacking-the-kinect-on-a-raspberry-pi)

Other useful links:
[Link1](http://ese350-pikachu.blogspot.de/2013/04/kinect-on-beaglebone.html?m=1)
[Link2](http://blog.3dsense.org/programming/programming-for-kinect-4-kinect-app-with-skeleton-tracking/)
[Link3](http://kinepeutics.blogspot.de/2012/04/ethernet-working-installing-kinect.html?m=1)

[A library for skeleton tracking which can be used in Linux.](http://arstechnica.com/gadgets/2012/03/igalia-releases-open-source-kinect-skeleton-tracking-library/)

[A tutorial for skeleton tracking using OpenNI.](http://learning.codasign.com/index.php?title=Skeleton_Tracking_with_the_Kinect)


**Summary:**
**Negative Sides for Kinect:**
* Kinect for using it directly on the Raspberry or Beagle is challenging and there aren't so many reliable documents that describes all the problems that we can encounter. 
* And also there is a possibility that it won't track the skeleton like we expect it to track even if we manage to do it. 


**Positive Sides for Kinect**
* We know that Kinect can be connected on Raspberry and Beagle and to connect it and make it work is not a problem since there are many tutorials. Skeleton tracking might be very challenging but we can use more simple data that we receive from Kinect and simply use that. For example in one of the tutorials they obtain the depth information of the middle of the camera. We can come up with a physical game to alter that data and change the direction of the snake like that. 
* Kinect is a new technology and it would be good for all of us to work on it to discover more and it would improve us very well.

My opinion: The best solution would be to connect a Windows Pc to Raspberry Pi with a simple XML-RPC connection between a Phyton and a C#(for kinect) program and transfer the directions that user choose with simple integers if we choose to have Kinect as an input method.
