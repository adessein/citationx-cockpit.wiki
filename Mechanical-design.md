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
### Redraw the lines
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

# Overall dimensions
According to my measurements, the the front panel measures 1403 x 452 mm. The command boards 1403 x 110 mm.  
On my local DIY store, I could buy MDF panels with dimensions 1200x800x3 mm (5€)  
At my hacker space, one of my friends has made [his own CO2 laser cutter machine](https://www.youtube.com/watch?v=SzknZ3EHMp4). He can load sheets no larger then than 750x750 mm.  


View texture Alt+Z  
Front panels have an angle of 90+45 deg  
118 mm * cos(45) = 83 mm (come forward by 8 cm)  

Front+AP 140 x 40 cm  
Board 140 x 11 cm  
Seen from front 40 + 8cm  

![](images/image5.png)

# Controls
## Seven segment display
In order to display the engine N1 and N2 speeds, I have bought 6x yellow 7-segment display (0.36" 7 Segment Display Tube 4-Bit LED TM1637 Module Red/Green/Blue/Yellow/White). The [7-segment block measures 30x14 mm](https://detail.1688.com/offer/558905007007.html) but [the size of the board is 40x24 mm](https://components101.com/displays/tm1637-grove-4-digit-display-module). Because of this constrain I had to increase the spacing between the displays.

![7seg-engines](images/7seg-engines.png)
![Module TM1637](images/item_XL_25709278_43262978.jpg)
