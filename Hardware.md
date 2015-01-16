# Hardware
The Raspberry Pi is powerful device, but we do need some additional components to be able to monitor the LED pulses
and/or magnetic pulses. The components are cheap and generally available. I bought the components from [Bits & Parts](http://www.bitsandparts.eu) in the Netherlands.

## Schematics
You can use the following schema and connect it to the Raspberry Pi (derived from 
[Diederich Kroeske's schema](http://gathering.tweakers.net/forum/list_message/43482152#43482152)). Make sure you use
the 3.3V VDC line of your Raspberry Pi. Putting 5V on your GPIO input lines will damage your Raspberry Pi. This schema can be used for an Arduino board as well, but use 5V VDC instead. Make sure you change R2 accordingly to compensate for the higher voltage.

![Schema](https://github.com/ramondeklein/energymeter/blob/master/images/schema.png)

If you do not have the input pin connected to anything, it will float. It is undefined, because it is not connected to anything until you press a button or switch. It will probably change value a lot as a result of receiving mains interference. To get round this, we use a pull-up or a pull-down resistor. In this way, the default value of the input can be set. It is possible to have pull up/down resistors in hardware and using software. In hardware, a 10K resistor between the input channel and 3.3V (pull-up) or 0V (pull-down) is commonly used. Our R1 resistor is attached to the 3.3V, so we are using a pull-up. The [RPi.GPIO module](https://sourceforge.net/p/raspberry-gpio-python/wiki/Inputs/) allows you to configure the Broadcom SOC to do this in software:

The LED and R2 are only useful for debugging purposes. Whenever a pulse is detected, then the LED flashes as well. If you don't need this functionality, then you can omit these parts (I would recommend it for debugging though).

Resistor capacities:

* R1: 10k&Omega; - 150k&Omega; (use higher resistance for higher sensitivity)
* R2: 270&Omega; (use lower for brighter LED)

You can also replace R1 with a resistor and add a variable resistor, so the sensitivity is adjustable. Make sure you
keep the R1 resistor (min. 10k&Omega;) to prevent a short-circuit when the variable resistor is set at a low resistance.

You'll find other schematics that accomplish the same task and might look less complex. The 555 is used in a
[Schmitt trigger configuration](http://en.wikipedia.org/wiki/Schmitt_trigger) to convert the analog signal of the
photo transistor into a digital signal. A Schmitt trigger has a built-in hysteresis preventing excessive pulses during the high/low transitions.

If you use a reed switch to monitor a gas meter, then you can use a 10k&Omega; resistor. Make sure you test different orientations for your reed sensor, because the polarity matters. When you want to monitor two or more meters (i.e. energy and gas), then you can duplicate this schema. You could use a single 556 instead of two 555s if you like.

I short-circuited my first reed sensor within 5 minutes. Fortunately, I ordered some spare parts, so I could continue. It seems they are pretty sensitive, so only (dis)connect the reed sensor when the power is switched off.


## Breadboard
It's best to try the hardware on a breadboard to make sure everything works with your setup. Depending on your
installation you might need to fiddle a bit with the resistors to get the appropriate resistor. When you put
everything on your breadboard, then it should look like this:

![Breadboard](https://github.com/ramondeklein/energymeter/blob/master/images/breadboard.png)

When buying a breadboard, don't forget to buy a 3.3V power supply, some female/female wires (to connect the RPi to
the breadboard) and a dozen male/male wires in various colors. You will need them.


## PCB
If you are satisfied with the results of your breadboard, then you might take the next step and create a nice PCB. There are numereous services where you can submit your PCB layout and they do most of the work for you. Such a PCB might look like this:

![PCB](https://github.com/ramondeklein/energymeter/blob/master/images/pcb.png)

You might replace the BPW40 photo transistor with a 2-pin connector and use a cable to connect only the photo transistor to your energy meter.

## Fritzing
I used [Fritzing](http://fritzing.org/) to design the schematics. It's free and works pretty easy for novice users. A complete example can be downloaded [here](https://github.com/ramondeklein/energymeter/blob/master/schematics/EnergyMeter.fzz).