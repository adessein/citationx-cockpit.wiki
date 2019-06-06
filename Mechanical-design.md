# From flightgear model to the laser cutter / CNC machine
In order to cut my MDF boards into panels of the Cessna Citation X cockpit, I had to follow this procedure:  
 1. Open the AC3 file with Blender  
 2. Export the cockpit into an SVG file  
 3. Fix and refine the drawing using Inkscape  
 4. Export the modules into  DXF files  
 5. Fix and refine the drawings using Cambam  
 6. Prepare the machining  
 7. Generate GCODE  
 8. Cut !

## STEP 1 - Open the AC3 file with Blender
[Blender](https://www.blender.org) is a free and open-source 3D computer graphics software.  

### Install plugin AC3 in Blender
Import-Export: AC3D (.ac) format  
[Tutorial on Flightgeam.org wiki](http://wiki.flightgear.org/Blender_AC3D_import_and_export)  
[AC3 plugin on Github](https://github.com/majic79/Blender-AC3D/tree/BL2.62)  

## STEP 2 - Export the cockpit into an SVG file
Export to SVG after changing the view point normal to surface  
[How do I align the viewport to a face normal?](https://blender.stackexchange.com/questions/15045/how-do-i-align-the-viewport-to-a-face-normal)  
[Video Youtube](https://www.youtube.com/watch?v=lOii2AZyt2k)  

## STEP 3 - Fix and refine the drawing using Inkscape
### Redraw the lines and adapt to the acual controls

### Use engraving font for texts
The texts should be written using [the extension Hershey Text](https://www.evilmadscientist.com/2011/hershey-text-an-inkscape-extension-for-engraving-fonts/) with provide an engraving font.  
To install the extension, I have not installed EggBot as suggested but :
 1. unzipied [eggbot2.7.1_linux.zip](https://github.com/evil-mad/EggBot/releases/download/2.7.1/eggbot2.7.1_linux.zip)  
 2. copied the content of the folder extensions into ~/.config/inkscape/extensions/ (it is OK to keep the structure while extracting and have a folder eggbot in extensions).  
 3. Started Inkscape  
 4. Used Render > Hershey Text  

In the screenshot below (from CamBam), *LH GEN* is written with Hershey Text but *RESET* and *Off* are not.  

![](images/image14.png)

## STEP 4 - Export the modules into DXF files  
## STEP 5 - Fix and refine the drawings using Cambam  
Continuous line are often slip into several Polylines. It is good practice to join them with a tolerance of 0.1 mm in order to obtain just one polyline.
## STEP 6 - Prepare the machining  
## STEP 7 - Generate GCODE  
## STEP 8 - Cut !
## Result
![](images/IMG-20190207-WA0003.jpeg)




# Panel dimensions
I have measured using Inkscape : the dimention of the front panel appers to be approximately 1403x452  mm.  
At the hardware shop, I could buy MDF panels of 1200x800x3 mm (5€ piece).  
At my hacker space, a member has made a C02 laser cutter machine. It can panels no larger than 750x750 mm.  
I have therefore decided to split the front pamel into 2 and attach them.  

The control console (with all the buttons) comes forward with an angle of 45 deg, over 8 cm (it is 118 mm high).

![](images/image5.png)

# List of used controls
## Push buttons
For the press buttons that configure the MFD diaplys (under the radio controls), I have used [Black 14 X 14mm Square 2Pin Momentary 1NO SPST Mini Push Button Switch](https://www.ebay.com/itm/153318952686).  
The vendor claims 14x14mm but I made a cutout of 13x13mm to make sure they do not move.  
![Squared momentary push buttons on ebay](images/s-l300.jpg)

## 7-segments displays
In order to display the engine N1 and N2 speeds, I have bought 6x yellow 7-segment display (0.36" 7 Segment Display Tube 4-Bit LED TM1637 Module Red/Green/Blue/Yellow/White).  
The [7-segment block measures 30x14 mm](https://detail.1688.com/offer/558905007007.html) but [the size of the board is 40x24 mm](https://components101.com/displays/tm1637-grove-4-digit-display-module).
Because of this constrain I had to increase the spacing between the displays.  

![7seg-engines](images/7seg-engines.png)
![Module TM1637](images/item_XL_25709278_43262978.jpg)
