# EFIS - Electrical flight instrument system

The EFIS of the Cesna Citation X  consists in 2 PDF, 2 ND and 1 EICAS. All 4 screens have the same dimensions, appox. 160x190 cm (WxH in vertical orientation) according to my measurement on the cockpit drawings extracted from the 3D model (read more in [[the mechanical section|Mechanical-design]]).

Is is possible to get the real ratio by looking at the property tree (/canvas/by-id/canvas[X]) : 900x1024 px i.e.1:1.14. 

## Which LCD screen to use ?
### 7-inch LCD screen for Raspberry-Pi on e-bay
There a plenty of small LCD screens on ebay. They cost approx. 20€ and have a display area that measures 86x154   mm. As the width is limited to 86 mm, the canvas will be 86x98 mm, only using 2/3 of the screen area.

In conclusion, if I use these 7-inch LCD, the canvas will be (ridiculously) small and use only 2/3 of the screen. For me, it does not worth spending 100 € for that result.

![7-inch LCD screen on ebay](https://i.ebayimg.com/images/g/M7IAAOSwa9dbutlt/s-l225.jpg)

[[images/EFIS.png]]  
*On this picture, the PFD are fullsize because diplayed by a computer screen, and the EICAS is smaller because rendered on a 7-inch LCD screen. ND displayed are not shown*

### Computer screen
The second solution is to use two computer screens bought at my local dump shop. With their size, each can cover a PFD and a ND. For the EICAS in the middle, I will temporally opt for the 7-inch screen.

## How to display the canvas on the screens ?
### FGQCanvas
[James Turner alias zakalawe](https://github.com/zakalawe) has developed a a standalone Qt program within the flightgear repository, that renders canvas. This program can be run on a separate computer, as long as it can connect to the computer running flightgear.

I have subtreed FGQCanvas [here](../../fgqcanvas).  
### Cross-compiling FGQCanvas for Raspbian
The problem is that FGQCanvas uses QWindow.setFlag which has been introduced in Qt 5.9. On the current Raspbian version (Stretch April 2019), only Qt 5.7 is available. It is therefore not possible to compile FGQCanvas on raspbian. I need to cross-compile it. I have actually contacted James Turner, who confired that he also did that, following [these instructions ](
https://wiki.qt.io/RaspberryPi2EGLFS).

Status : I am working on it.
