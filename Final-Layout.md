We have decided to use the following layout as the final layout for the following reasons.
![Final Layout](http://i60.tinypic.com/nxnqkw.jpg)
* It is close to original Pac-man layout.
* It is symmetric.
* It is not very hard to implement with connection points since it is neat. This means that we don’t have to cut many small pieces of strips and we can construct it with long strips.
* It looks nice.
* It is challenging for player.
* It is fair for both players and doesn’t have dead ends for Pac-Man.
* It has 64 connection points and it is not an overhead for its logical representation in data structure.
* 312 leds are used. 

We have decided about the physical and logical connections of leds and leds indexes which is the following image.
![Physical connections of layout](http://i58.tinypic.com/atww76.jpg)
We have decided about the layout details : 
* Number of required leds: 312
* Number of required pins: 208
* Number of required wire: 5.6 meters

The area of this layout is 26led * 28led, 0.8125m * 0.875m .

In the image above, we have used two and a half led strips where a large number of leds in the third strip will be useless so we have decided to use two led strips instead of using two and a half led strips and we have changed the physical and logical connections of leds and leds indexes which is the following image.
![Physical connections of final layout](http://i62.tinypic.com/2woxem0.jpg)


We have decided to use the original Pacman sound effects for starting the game , winning , game over , resetting the game and all other features . 

We have decided about the feedbacks in terms of leds and buttons as following:
* For starting: pressing start button(natural mapping).
* For restarting: press start button again.
* For terminating and setting device idle: pressing termination button next to start button.
* Winner feedback: all leds become into winner's color.

