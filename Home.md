# Introduction
This project aims to show how to make your induction cooker Caso Pro 3500 to be controlled via a web app or, in general, to enable your Caso Pro to be controlled remotely and to be operated in some automated use cases. 


***

**Some words ahead: stop reading here if you don't want to void the induction cooker's warranty or if you are not fully understand what you are doing! Playing with electricity is dangerous for life! You have been warned.**

***


# The Problem
I do some beer brewing in my spare time and i want my induction cooker to turn on or turn off automatically, when a particular temperature is reached. As many induction cookers in the world, the Caso Pro 3500 cannot be just turned on in order to heat, it requires some _setup_, to be exact, it starts in a standby mode, then you have to press the "power" button, then choose the operation mode: "watt", "temperature" or "timer" controlled, then in case of "watt" mode – set up the heating level with the "Up" and "Down" buttons... as you see, there are many manual steps to do between the cooker being OFF and ON. 

# The Solution
As i figured out, there is no other way to solve the problem, as pressing the buttons in some defined order in order to
set up the cooker. This is exactly what i want to do with my induction cooker here - i will show how to "press the buttons". In this case, i want to hook up the "Power", "Watt", "Up" and "Down" buttons (the other two are of no interest for me). For this purpose, we will use a Raspberry Pi, which will short-curcuit on these four buttons, but not directly – we will use a relay board with four relays. (Although the Caso Pro 3500 uses 5V in the control curcuit of the panel, 
it makes more sense to protect the Raspi's curcuits by using a relay module.)

# Preparation
In order to implement all this, i will use my Raspberry Pi (it is the first model, but it does not matter) i bought a 4-channel relay board, a 2m long 16 way ribbon cable, a bread board and a bunch of male/female wire connectors. Besides these, you will need some soldering station, tin-solder and some thin knife, i use a modelling knife. Some electrical tape may also come handy in order to organize wirings inside.

![needed stuff](https://github.com/aellwein/aellwein.github.io/blob/master/casopro/IMG_2491.jpg)

Of course, the induction cooker and some fitting screwdriver for disassembly.

![stuff2](https://github.com/aellwein/aellwein.github.io/blob/master/casopro/IMG_2493.jpg)

Optionally you can use the GPIO breadboard adapter for Raspi together with a ribbon cable, 
but it is not really necessary:

![gpioadapter](https://github.com/aellwein/aellwein.github.io/blob/master/casopro/IMG_2492.jpg)

# Disassemble Caso Pro

So let's start with disassembly of the induction cooker. Turn it over carefully and place it to some safe ground.
Unscrew the adjustment foot. Take out the cooler protection grid and unscrew the nine screws on the 
perimeter of the bottom side.

![bottom side](https://github.com/aellwein/aellwein.github.io/blob/master/casopro/IMG_2495.jpg)

Carefully put the bottom of the cooker aside, take care of the connector between the panel and the board.

![inside](https://github.com/aellwein/aellwein.github.io/blob/master/casopro/IMG_2496.jpg)

This is the part with the induction spiral and the actual cooker, not of the interest here:

![innerside](https://github.com/aellwein/aellwein.github.io/blob/master/casopro/IMG_2498.jpg) 

The top part of the cooker contains the circuit board of the control panel with the buttons. The board is connected 
via small cable to the main board of the induction cooker. Here is how it looks like, the panel is turned up side down:

![panel](https://github.com/aellwein/aellwein.github.io/blob/master/casopro/IMG_2500.jpg)

If you look on the panel upside down, you can recognize the points where the buttons are soldered in:

![solderings](https://github.com/aellwein/aellwein.github.io/blob/master/casopro/IMG_2500_1.jpg) 

The buttons all have 4 soldering points on the PCB. So for every button we want to control, we need two wires, first connected to one of upper soldering points and a second connected to one of the lower, no matter which one (they are shortened in upper/lower row). In my use case, i am only interested in Power/Watt/Up/Down buttons. So i use the 8 wires
from the right (i remembered them by the color code) and then prepare the ribbon cable by splitting the wires with a model knife:

![splitwires](https://github.com/aellwein/aellwein.github.io/blob/master/casopro/IMG_2502.jpg)

After preparing the wires i solder them onto the board in the designated points. This is it! No more intrusion 
is needed.

![connections](https://github.com/aellwein/aellwein.github.io/blob/master/casopro/IMG_2504.jpg)

The other end of the ribbon cable is put through the vent slots on the backside of the cooker.

![slots](https://github.com/aellwein/aellwein.github.io/blob/master/casopro/IMG_2501.jpg)

Now put together the device: put the bottom part over the upper part, be careful, pay attention that the wires are not going over induction spiral, but aside. After putting it together, screw all the screws, the ribbon cable should came free from the back side of the induction cooker. 

Now we will prepare the connection to the relays and the Raspberry Pi. Split the wires with the thin or model knife.   

![prepare](https://github.com/aellwein/aellwein.github.io/blob/master/casopro/IMG_2505.jpg)

We also have to tin the wires to make them hard, for relay connection. 

![tin](https://github.com/aellwein/aellwein.github.io/blob/master/casopro/IMG_2506.jpg)

I recommend to test the relay board (e.g. with LEDs) to determine how it works. Some of the relays react on 
HIGH pitch and some on LOW. So does mine. You may have to make some adjustments to the source code in order
to meet your own use case. It is also advisable to test which connectors are open and which are closed on default.
Do only connect the relay connectors which are not shortened, otherwise you may put damage to your device.
 
After connection, you should have something like this:
![relay connect](https://github.com/aellwein/aellwein.github.io/blob/master/casopro/IMG_2507.jpg)

To connect to the Raspberry Pi, i used the following GPIO pins:
* Pin No. 12 (GPIO18) for controlling "Power" button
* Pin No. 16 (GPIO23) for controlling "Watt" button
* Pin No. 18 (GPIO24) for controlling "Up" button
* Pin No. 22 (GPIO25) for controlling "Down" button

You will also find those mappings in ``handlers.py``. Please adjust as appropriate.
![pins](https://github.com/aellwein/aellwein.github.io/blob/master/casopro/IMG_2508.jpg)

Connect the leads on the breadboard and voila, you are ready to test.

![finishing](https://github.com/aellwein/aellwein.github.io/blob/master/casopro/IMG_2509.jpg)
![finishing2](https://github.com/aellwein/aellwein.github.io/blob/master/casopro/IMG_2510.jpg)

After the software setup, you can play around with the web app by controlling your CasoPro!
Here is a little video:

[![Little Demo](https://github.com/aellwein/aellwein.github.io/blob/master/casopro/preview.png)](https://www.youtube.com/watch?v=2UwJkc3DaE4)

