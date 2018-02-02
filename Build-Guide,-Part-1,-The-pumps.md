Each [KCS-Plus SM8B04 Pump](https://www.aliexpress.com/store/product/Kamoer-chemical-peristaltic-pump-with-stepper-motor/500411_32715399829.html) is connected to a [Sparkfun Big Easy Driver](https://www.sparkfun.com/products/12859).  Two of the drivers are connected to one of [Adafruit 3V Pro Trinket Arduino Boards](https://www.adafruit.com/product/2010).

This comprises one set of pumps.  You can add as many sets as you want (up to 100 sets/200 pumps) by connecting the SCL, SDA, GND, and 12V wires in parallel.

The pumps can draw a lot of power so use heavy wiring for the 12V/GND.  Everything else can be thin wire.  I used solid 18 Gauge wire for 12V/GND and CAT6 Ethernet cable wire for everything else. I soldered all connections aside from final connection to the pumps. The pumps come with connectors that fit nicely on standard header pins.

The SCL, SDA, and GND lines also need to connect to the Raspberry Pi. You could connect them directly, but I wanted to house the Pi in a separate enclosure so I connected those 3 lines to a [RJ45 Keystone](http://a.co/aqkv6QH) and then use ethernet cable to connect the the pump enclosure to the reaction chamber enclosure that houses the Raspberry Pi. 

### Pump/Driver(A) - > Trinket
Driver ST -> Trinket D9  
Driver DR -> Trinket D10  
Driver M1 -> Trinket D11  
Driver M2 -> Trinket D12  
Driver M3 -> Trinket A1  
Driver EN -> Trinket A2  

### Pump/Driver(B) - > Trinket
Driver ST -> Trinket D3  
Driver DR -> Trinket A0  
Driver M1 -> Trinket D5  
Driver M2 -> Trinket D4  
Driver M3 -> Trinket D6  
Driver EN -> Trinket D8  

### Trinket -> Raspberry Pi
Trinket A4 -> Raspberry Pi I2C SDA  
Trinket A5 -> Raspberry Pi I2C SCL  

## Wiring Diagram
Here is a wiring diagram showing  2 sets of pumps (4 pumps).  It is easy to see how additional sets could be added.   

[![Pump Wiring Diagram](https://github.com/cypho/auto-titrator/blob/master/Pictures/Fritzing/DosingPumps.png)](https://raw.githubusercontent.com/cypho/auto-titrator/master/Pictures/Fritzing/DosingPumps.png)

## Mounting

I mounted the pumps on a box made out of 1/4" black plexiglass. To dampen vibrations from the pumps, I drilled the mounting holes a bit larger than needed and placed rubber grommets into holes.  Then I ran the mounting screws through the grommets.  I used the same grommets on the holes for the tubing because I thought it looked nice.

[![Pump Photo](https://github.com/cypho/auto-titrator/blob/master/Pictures/Photos/IMG_20171209_231650.jpg)](https://raw.githubusercontent.com/cypho/auto-titrator/master/Pictures/Photos/IMG_20171209_231650.jpg)
[![Pump Wiring](https://github.com/cypho/auto-titrator/blob/master/Pictures/Photos/IMG_20171209_233212.jpg)](https://raw.githubusercontent.com/cypho/auto-titrator/master/Pictures/Photos/IMG_20171209_233212.jpg)
