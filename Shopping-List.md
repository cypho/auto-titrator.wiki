The products/vendors listed below are the sources I used. Most of these items could be found from different vendors or replaced with slightly different products.

## AliExpress
* 4x-12x [Kamoer KCS-Plus Pumps - Model SM8B04 - 12V, 8 rollers, B04 tubing](https://www.aliexpress.com/store/product/Kamoer-chemical-peristaltic-pump-with-stepper-motor/500411_32715399829.html)
* [Kamoer peristaltic pump straight tube connector **Size 3/32**](https://www.aliexpress.com/item/Kamoer-peristaltic-pump-straight-tube-connector-Hose-Silicone-Tube-Linker-connector-tube/32827975628.html)

4 pumps are needed for Alkalinity.  An additional 3 are needed for Calcium.  And one more is needed for Magnesium.  I stopped at 8, but you may want to add another 3-4 pumps, so you can dose Alk, Ca, and Mg supplements based on the test results.

Order extra connectors because they are easy to break and it is hard to find replacements. The pump is designed to use Kamoer's 3/32 connectors. Even though the tubing is 1/16, the 1/16 connectors do not fit the pump.  This apparently even confuses Kamoer.  In one of my orders they included a few extra 1/16 connectors for free.  That would have been wonderful aside from the fact the 1/16 connectors don't fit the pump.

NOTE - I have not finished building the Calcium and Magnesium tests so I am not yet sure that portion of the project works.

## Sparky's Widgets
* [MinipH pH interface](https://www.sparkyswidgets.com/product/miniph/)
* [I2C Isolation breakout](https://www.sparkyswidgets.com/product/i2c-isolation-breakout/)

None of Sparky's stuff is ever listed as "in stock".  Go ahead and order it and be prepared to wait a long time for sparky to assemble the parts. Although there are other pH boards that you could order without the wait, I think these are worth the wait.

## Bulk Reef Supply
* [Pinpoint pH Probe](https://www.bulkreefsupply.com/pinpoint-ph-replacement-probe.html)

This is probably not the best probe, but I know this one works. My pinpoint probe has been in service for over a year and is still working very well. However if a faster reacting probe can be found, that would be a very nice improvement.

## Adafruit
* [RGB Color Sensor](https://www.adafruit.com/product/1334)
* 2x-6x [Adafruit Pro Trinket - 3V 12MHz](https://www.adafruit.com/product/2010)

Each Trinket will command 2 peristaltic pumps.

Color sensor is only used for the Calcium and Magnesium tests.  If you only plan to do Alkalinity, you can leave this out.  I have not actually tried the Ca or Mg tests yet, so I am not yet positive this part will do what we need it to. 

## Sparkfun
* [SparkFun Motor Driver - Dual TB6612FNG (1A)](https://www.sparkfun.com/products/14451)
* [Raspberry Pi Zero W](https://www.sparkfun.com/products/14277)
* 4x-12x [Big Easy Driver](https://www.sparkfun.com/products/12859)
* 4x-12x [Small Heatsink](https://www.sparkfun.com/products/11510)
* [Theragrip Thermal Tape](https://www.sparkfun.com/products/9771)

You need one Big Easy Driver and one heatsink per peristaltic pump.

Raspberry Pi Zero is plenty powerful, but if I were to do it over I might go with the full sized Pi because it has an ethernet jack.  Wifi works but was more difficult may be less reliable than a wired connection.

## ServoCity
* [2600 RPM Micro Gear Motor](https://www.servocity.com/2600-rpm-micro-gear-motor)
* [Micro Gear Motor Enclosure](https://www.servocity.com/micro-gear-motor-enclosure)
* [1.54" Mini Channel](https://www.servocity.com/1-54-mini-channel)
* [Lightweight Set Screw Hub 3mm Bore](https://www.servocity.com/lightweight-set-screw-hub-3mm-bore)
* 2x [6-32 Black-Oxide Socket Head Machine Screws 0.250" (1/4)](https://www.servocity.com/6-32-black-oxide-socket-head-machine-screws)

I used a longer piece of Mini-Channel and cut it down 1.54" when I found the piece I ordered to be too long. The 1.54" should be perfect as is.

I used the 2600 RPM motor not knowing what speed would be best. It does work, but a different motor might work be better. I am driving it at the lowest speed I can without the motor stalling, so a slower motor may be better. The stirrer is the noisiest component in my build; a different motor might be quieter.

## Amazon
* [Tygon B-44-3 PVC Beverage Tubing, 1/16" ID](http://a.co/5sWVvkt)
* [Mean Well LPV-100-12 100W Power Supply](http://a.co/iLGbYbj)
* [Ailavi DC-DC 12V/24V To 5V 3A USB](http://a.co/11DmQSv)
* [1/4" black plexiglass](http://a.co/bnltJGm)
* [10ul pipette tips](http://a.co/0TlXGXM)
* 2 [RJ45 Keystones](http://a.co/aqkv6QH)

### Chemicals for Alkalinity Test
* [0.01N Hydrochloric Acid](http://a.co/cxiRY7o)
* OR [0.1N Hydrochloric Acid](http://a.co/eXGekJM)

Using 0.1N HCl instead of 0.01N HCl reduces the cost of reagents dramatically (they cost the same but you get 10x as many tests out of a bottle of 0.1N) but it also magnifies the impact of any errors delivering the acid by 10x. 

I have used both acid strengths and both produced acceptable results. I have not decided yet which I will use long term.

### Chemicals for Calcium Test
* [Hydroxynaphthol Blue](http://a.co/2wRkIEj)
* [Sodium Hydroxide](http://a.co/8bNoW0N)
* [EDTA](http://a.co/8VzFl0I)

I originally tried a 0.1M NaOH solution.  That was not strong enough.  1M is needed. Unlike the HCl and EDTA, you don't need to know the strength of the NaOH solution with any precision, so you can mix your own NaOH solution from solid NaOH pellets.  

I am not sure if 0.01M is an appropriate concentration for the EDTA, but that seems to be the most common strength so that is what I am going to start with.


### Chemicals for Magnesium Test
* All of the chemicals in the Calcium Test section.
* [Calmagite](http://a.co/4VKtQUE)

You can do Ca test without doing Mg, but you need all of the supplies for the Ca test to do the Mg test.  This is because the Mg titration is actually measuring Ca + Mg. To determine the Mg you have to also do the Ca titration so you can subtract the result from the Mg+Ca titration.

NOTE: The chemicals above are what I plan to use for Ca and Mg, but I have not actually confirmed the Ca and Mg tests work.

## Ebay
* 10x 1/4"x1/8" N52 Neodymium Disc Magnets
* BIPEE 7pcs Octagon PTFE Magnetic Stirrer Mixer Stir Bars White Color
* Generic DC Barrel Jack 5.5x2.1mm 12V Panel Mount for Wall Supplies
* Rubber Grommets 3/16" Inner Diameter Fits 5/16" panel hole 1/4" Groove
