# How to
## Manage several digital inputs/outputs

## Manage several potentiometers
The solution is to use a 8-channel analog multiplexer 74HC4051. This component connects its Z terminal to one its Y0-Y7 terminals according to the 3-bits address read on its terminal S0-S3 (S3 is the MSB).

## Manage several 7-segments displays
I have used TM1637 modules with 4x 7-seg displays. The solution I have found is to multiplex the data line (DIO) and the clock (CLK). I have used two 74HC4051, but I could have used a double multiplexer.
For 4x TM1637 modules I need to multiplex DIO, CLK, and I need 3 address bits L0-L3. Meaning that I need at 5 IO.
I have decided to use a small Pro Micro to manage TM1637.  

The Pro Micro receives the values to display form the master ESP32 vie I2C.  

![Module TM1637](https://cf3.s3.souqcdn.com/item/2017/10/15/25/70/92/78/item_XL_25709278_43262978.jpg)

# Architecture
## The main board
## The pilot board
## The copilot board
## The autopilot board

[[images/Main_20190516201537.png]]  
Main board

[[images/Pilot_20190516201921.png]]
Pilot board


