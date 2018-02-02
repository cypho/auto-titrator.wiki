The reaction chamber contains: 
* glass vial
* several tubes with pipette tips at the top of the vial to add sample, reagents, and rinse water
* another tube at bottom of vial for drain
* magnetic stirrer
* pH probe and related circuitry
* color sensor

## The vial
Smaller diameter vials will require permit smaller samples to be tested since the minimum sample size is determined by how much liquid is required to submerge the tip of the pH probe.  But the vial diameter needs to be large diameter enough to fit the pH probe and magnetic stir bar.  

I used a small sampling glass from Harpoon brewery.  The diameter is about 2 inches is about 4oz.  This glass can do samples from around 12 ml up to around 100ml. I'm sure it is not ideal, but it is what had laying around and it is working fine for me.

## Tubing and pipette tips

Tubes from the pumps deliver sample, reagents, and rinse water into the vial. And another tube will drain the vial. I used small diameter tubing so less liquid so there is as little liquid as possible hanging out in the tube.
* [Tygon B-44-3 PVC Beverage Tubing, 1/16" ID](http://a.co/5sWVvkt)

A standard water droplet is around 0.05 ml (20 drops in one ml) is quite large.   When using 0.1N HCl and a 10 ml sample, each droplet would represent 0.5 meq/l of alkalinity.  The whole titration would be over in 5 - 10 drops depending on the alkalinity. This would severely limit the precision of the test.

The small pipette tips solve this problem.
* [10ul pipette tips](http://a.co/0TlXGXM)


The tips are made of a hydrophobic material that water does not like to stick to, and have a very small diameter so when you run the pump at high speed, instead of forming large droplets, the water leaves the in a high velocity stream.

By running the pump at high speed for a fraction of a second and then abruptly cutting it off, we are able to add reagent in increments around 50x smaller than a normal water droplet. 

To ensure the drain pipette tip is at the very bottom and is able to fully drain the vial, I tied it to the end of the pH probe. To hold the pH probe and the other pipette tips I drilled some holes in a piece of plexiglass.  

[[https://github.com/cypho/auto-titrator/blob/master/Pictures/Photos/IMG_20171209_233939.jpg|Pipette Tips|width=250px]]
[[https://github.com/cypho/auto-titrator/blob/master/Pictures/Photos/IMG_20171209_234710.jpg|Pipette Tips|width=250px]]

[[https://github.com/cypho/auto-titrator/blob/master/Pictures/Photos/IMG_20171209_234124.jpg|Pipette Tips|width=500px]]

## Magnetic Stirrer
A small motor spins some magnets under the vial which will spin the magnetic stir bar in the vial. The parts I used for this are:
* [SparkFun Motor Driver - Dual TB6612FNG (1A)](https://www.sparkfun.com/products/14451)
* [2600 RPM Micro Gear Motor](https://www.servocity.com/2600-rpm-micro-gear-motor)
* [Micro Gear Motor Enclosure](https://www.servocity.com/micro-gear-motor-enclosure)
* [1.54" Mini Channel](https://www.servocity.com/1-54-mini-channel)
* [Lightweight Set Screw Hub 3mm Bore](https://www.servocity.com/lightweight-set-screw-hub-3mm-bore)
* 2x [6-32 Black-Oxide Socket Head Machine Screws 0.250" (1/4)](https://www.servocity.com/6-32-black-oxide-socket-head-machine-screws)
* 10x  1/4"x1/8" N52 Neodymium Disc Magnets

To assemble:
1. Place the motor in the motor enclosure. 
1. Attach screw hub to motor shaft
1. Attach aluminum channel to screw hub
1. Glue (and ziptie) magnets into channel aluminum 
1. Mount the assembly below the vial as close as you can get it without it touching the vial.
1. Wire motor to motor driver

I used the 2600 RPM motor not knowing what speed would be best. It does work, but a different motor might work be better. I am driving it at the lowest speed I can without the motor stalling, so a slower motor may be better. The stirrer is the noisiest component in my build; a different motor might be quieter.

[[https://github.com/cypho/auto-titrator/blob/master/Pictures/Photos/IMG_20171213_201247.jpg|Magnetic Stirrer|width=500px]]

[[https://github.com/cypho/auto-titrator/blob/master/Pictures/Photos/IMG_20171209_234223.jpg|Magnetic Stirrer|width=250px]]
[[https://github.com/cypho/auto-titrator/blob/master/Pictures/Photos/IMG_20171209_234256.jpg|Magnetic Stirrer|width=250px]]

[[https://github.com/cypho/auto-titrator/blob/master/Pictures/Photos/IMG_20171213_201304.jpg|Magnetic Stirrer|width=500px]]


## pH probe & ciricity

* [Pinpoint pH Probe](https://www.bulkreefsupply.com/pinpoint-ph-replacement-probe.html)
* [MinipH pH interface](https://www.sparkyswidgets.com/product/miniph/)
* [I2C Isolation breakout](https://www.sparkyswidgets.com/product/i2c-isolation-breakout/)
* [RGB Color Sensor](https://www.adafruit.com/product/1334)

The pH interface is pretty straightforward.  The BNC connector on the probe connects to the pH interface, which connects to the i2c isolator, which connects to the pi. 

Initially I was not sure if the i2c Isolation part was actually required since there are no other wires in the vial, so I tried it without the i2c Isolation part.  It is - I was not able to get valid measurements without the isolation chip.

The Pinpoint probe is probably not the best probe, but I know that one works. My pinpoint probe has been in service for over a year and is still working very well. 

However if a faster reacting probe can be found, that would be a very nice improvement. With that goal, I also tried a [glass liquid filled probe](http://a.co/7gUSYGx) which turned out to not be appropriate for this project. The probe only lasted 2 days before it ran out of liquid. It is refillable but I didn't have any refill solution on hand since I did not expect it to run out quite so fast.  I don't know if all liquid probes need to be refilled that often or if I just choose the wrong probe. It did not last long enough to find out if it was going to improve performance. But even if it would improve performance, unless I add another pump to automatically refill the probe a few times every day, that probe is not going to work out.  


## Wiring Diagram


[![Reaction Chamber Wiring Diagram](https://github.com/cypho/auto-titrator/blob/master/Pictures/Fritzing/ReactionChamber.png)](https://raw.githubusercontent.com/cypho/auto-titrator/master/Pictures/Fritzing/ReactionChamber.png)


## More photos


[[https://github.com/cypho/auto-titrator/blob/master/Pictures/Photos/IMG_20171209_234041.jpg|width=400px]]
[[https://github.com/cypho/auto-titrator/blob/master/Pictures/Photos/IMG_20171209_235245.jpg|width=400px]]
[[https://github.com/cypho/auto-titrator/blob/master/Pictures/Photos/IMG_20171209_235304.jpg|width=400px]]
[[https://github.com/cypho/auto-titrator/blob/master/Pictures/Photos/IMG_20171209_234450.jpg|width=400px]]
[[https://github.com/cypho/auto-titrator/blob/master/Pictures/Photos/IMG_20171209_234525.jpg|width=400px]]
