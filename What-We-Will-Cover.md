# What We Will Cover

The basic idea for this month is to understand how connecting a device to a GPIO with low impedance or resistance
can be bad. The GPIO pins will provide a small amount of current at a set voltage. Depending on the pin it may
just go high to a max of 5 volts, or to ground (GND). 

We will follow some examples to show how powering something like a LED may require a resistor to limit current
flow. It's normally termed a pull up or pull down resistor.

[Sparkfun](https://learn.sparkfun.com/tutorials/pull-up-resistors) provide an excellent tutorial. This shows 
the basics of how to connect something to your micro controller, and concentrates on a pull up with a push
button.

The ARM web portal at mbed also do a fully worked example which we will use to switch on a red, green and blue
LED to our micro controllers. You can see the full example [here](https://os.mbed.com/users/yoonghm/notebook/digital-output/), but for the exact tutorial go to Example 4 on this page.

Or if you like you can read below of the cut down version.

## LED Light

The LED light you are using will have a slightly longer pin on one side which indicates a +ve leg as shown below. The short leg of our led will be connected to our GND pin. See the diagram below taken from the ARM web site:

![LED light diagram](https://github.com/SRUK-IoT-Meetup/assets/blob/master/images/led.png)

The positive side will be connected to our resistor. Making sure we don't have a short by having a resistor between
the LED and the GPIO pin.

You will need 3 LED's and 3 10k Ohm resistors with jumper wires.


## The Bread Board

Our bread board has a number of rows and lines. Across the top and bottom of the bread board (top and bottom 2 rows)
the lines of wholes all connected together - providing a continuous line of connectivity. This is typically used to 
carry GND or +ve power for other parts of the circuit.

The columns in between are connected electrically in a vertical fashion for each column. The circuit breaks in the 
center. This is used to connect jumper wires or components to pins on your micro controller.

Connect your pins using jumper wires to a spare column. Then on a column connected to a jumper wire connect one end
of your resistor. The other end of the resistor should be on a spare column.

Lastly connect your +ve LED pin to the end of your resistor.
Do this for each resistor and LED light. Have a look at the photo below taken from the ARM website.

![LEDs on a breadboard](https://github.com/SRUK-IoT-Meetup/assets/blob/master/images/rgb1.jpg)

The micro controller has a program written to use pins:

LED	Positive End	Negative End
Red	p5	GND
Green	p6	GND
Blue	p7	GND


## The Program

The program below runs on the mbed micro controller. If you have not looked at the [getting started](https://os.mbed.com/getting-started/) web page for the
mbed it will tell you how to get up and running. 

Otherwise you can study, cut'n'paste and use this program in the online [embedded compiler](https://os.mbed.com/compiler/). Hit compile and save the binary file onto your mbed mass storage device.

Once you have done this simply hit the reset button.

```code

#include "mbed.h"
 
DigitalOut red  (p5);
DigitalOut green(p6);
DigitalOut blue (p7);
 
int main() {
    red = 1;
    green = blue = 0;
    wait(0.2);
    
    green = 1;
    red = blue = 0;
    wait(0.2);
 
    blue = 1;
    red = green = 0;
    wait(0.2);
}

```





