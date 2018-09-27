# What We Will Cover

The basic idea for this month is to understand how connecting a device to a GPIO with low impedance or resistance
can be bad. The GPIO pins will provide a small amount of current at a set voltage. Depending on the pin it may
just go high to a max of 5 volts, or to ground (GND). 

We will follow some examples to show how powering something like a LED may require a resistor to limit current
flow. It's normally termed a pull up or pull down resistor.

[Sparkfun](https://learn.sparkfun.com/tutorials/pull-up-resistors) provide an excellent tutorial. This shows 
the basics of how to connect something to your micro controller.
