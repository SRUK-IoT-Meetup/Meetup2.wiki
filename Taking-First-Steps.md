# Taking First Steps

If you are new to github and git, resistors and so on this is for you!
Otherwise you can skip!


## Getting The Repo Downloaded

In your working directory you can get all content we will be using by cloning from the Meetup2 repo.
One way is to create an SRUK IOT directory then clone the repo you want. So from the command line do:

```shell

   $ mkdir sruk-iot-meetup
   $ cd sruk-iot-meetup
   $ git clone https://github.com/SRUK-IoT-Meetup/Meetup2.git

```

## Lear About LED's

We will be using small low powered [LED lights](https://en.wikipedia.org/wiki/Light-emitting_diode).
They are low power light emitting diodes. Simple fact is that being a diode it conducts in one direction.
This means that if you supply from a power supply with low impedance you will get high current!!!

See if you can learn what side is +ve and what side is -ve with our Diode?


## Learn About GPIO

Each micro controller has a row of pins where you can connect to your bread board or directly with our
jumper cables. Your program will control each pin to perform a function. For example the mbed has [this pin configuration](https://os.mbed.com/users/fraserphillips/notebook/mbed-gpio-pin-table/). The pins are called
GPIO pins. General Purpose Input & Output.

Use Google to find out the pin configuration of the micro controller that you have.

## Color Codding Resistors

As mentioned previously, you will need to use a resistor to limit the current flow in your simple LED
light. Resistors have color bands to represent it's impedance measured in Ohms.
The chart shows how to measure the impedance of resistors. 

![resistor color chart](https://github.com/SRUK-IoT-Meetup/assets/blob/master/images/resistor_4_band_code.gif)

[resistor color chart](https://github.com/SRUK-IoT-Meetup/assets/blob/master/images/resistor_4_band_code.gif)


 