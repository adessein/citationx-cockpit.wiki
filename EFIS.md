# EFIS - Electrical flight instrument system

The EFIS of the Cesna Citation X  consists in 2 PDF, 2 ND and 1 EICAS. All 4 screens have the same dimensions, appox. 160x190 cm (WxH in vertical orientation) according to my measurement on the cockpit drawings extracted from the 3D model (read more in [[the mechanical section|Mechanical-design]]).

Is is possible to get the real ratio by looking at the property tree (/canvas/by-id/canvas[X]) : 900x1024 px i.e.1:1.14. 

## Which LCD screen to use
### 7-inch LCD screen for Raspberry-Pi on e-bay
There a plenty of small LCD screens on ebay. They cost approx. 20€ and have a display area that measures 86x154   mm. As the width is limited to 86 mm, the canvas will be 86x98 mm, only using 2/3 of the screen area.

In conclusion, if I use these 7-inch LCD, the canvas will be (ridiculously) small and use only 2/3 of the screen. For me it does not worth spending 100 € for that result.

![7-inch LCD screen on ebay](https://i.ebayimg.com/images/g/M7IAAOSwa9dbutlt/s-l225.jpg)

### Computer screen
The second solution is to use two computer screens bought at my local dump shop. With their size, each can cover a PFD and a ND. For the EICAS, I will temporally opt for the 7-inch screen.

## How to display the canvas on the screens ?
### FGCanvas
### Cross-compiling FGCanvas for Raspbian
