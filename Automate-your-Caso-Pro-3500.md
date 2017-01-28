# Introduction
This project aims to show how to make your induction cooker Caso Pro 3500 to be controlled via a web app or, in general, to enable your Caso Pro to be controlled remotely and to be operated in some automated use cases. 


***

**Some words ahead: stop reading here if you don't want to void the induction cooker's warranty or if you are not fully understand what you are doing! Playing with electricity is dangerous for life! You have been warned.**

***


# The Problem
I do some beer brewing in my spare time and i want my induction cooker to turn on or turn off automatically, when some temperature is reached. As many induction cookers in the world, the Caso Pro 3500 cannot be just turned on in order to heat, it requires some _setup_, to be exact, it starts in a standby mode, then you have to press the "power" button, then choose the operation mode: "watt", "temperature" or "timer" controlled, then in case of "watt" mode – set up the heating level with the "Up" and "Down" buttons... as you see, there are many manual steps to do between the cooker being OFF and ON. 

# The Solution
As i figured out, there is no other way to solve the problem, as pressing the buttons in some defined order in order to
set up the cooker. This is exactly what i want to do with my induction cooker here - i will show how to "press the buttons". In this case, i want to hook up the "Power", "Watt", "Up" and "Down" buttons (the other two are of no interest for me). For this purpose, we will use a Raspberry Pi, which will short-curcuit on these four buttons, but not directly – we will use a relay board with four relays. (Although the Caso Pro 3500 uses 5V in the control curcuit of the panel, 
it makes more sense to protect the Raspi's curcuits by using a relay module.)

# Preparation
In order to implement all this, i will use my Raspberry Pi (it is the first model, but does not matter) i bought a 4-channel relay board, a 2m long 16 way ribbon cable, a bread board and a bunch of male/female wire connectors. Besides these, you will need some soldering station and tin-solder. Some electrical tape may also come handy in order to organize 
wirings inside.

![needed stuff](https://github.com/aellwein/aellwein.github.io/blob/master/casopro/IMG_2491.jpg)

Of course, the induction cooker and some fitting screwdriver for disassembly.

![stuff2](https://github.com/aellwein/aellwein.github.io/blob/master/casopro/IMG_2493.jpg)

Optionally you can use the GPIO breadboard adapter for Raspi together with a ribbon cable, 
but it is not really necessary:

![gpioadapter](https://github.com/aellwein/aellwein.github.io/blob/master/casopro/IMG_2492.jpg)


