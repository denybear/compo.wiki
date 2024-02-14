# Required hardware
My own hardware is the following:

* Raspberry PI : 3B headless
* a midi keyboard: mine is AKAI MPK mini (mk II)
* a midi control surface: mine is Novation Launchpad mini (mk II)
* optionally groovebox for MIDI CLOCK (and great drums!): Novation Circuit
* a soundcard connected to audio OUT: mine is small USB-jack audio out costing less than 5 EUR

Of course, any model of Raspberry greater or equal to 3B should work. Similarly, any USB soundcard will work; any keyboard, provided it has a MIDI output; and any MIDI control surface, as long it is MIDI.
However, some parts of code are very hardware-dependent, so code adjustments should likely be done to accommodate other hardware.

Diagram of the setup:



# Setup
## Installing OS and software
1. Use RPI imager ([link](https://www.raspberrypi.com/software/)) to install **regular** PI OS on your raspberry.
2. Remember to click CTRL+SHIFT+X when in Imager to access the advanced options, or click the relevant button. From there, you can enable VNC, SSH, WIFI, and set locales.
3. Boot your RPI and update current system:  

		sudo apt update  
		sudo apt upgrade


4. Install essential software: Jack audio, a2jmidid, ligconfig9  

		sudo apt install jackd2  
		sudo apt install a2jmidid  
		sudo apt install libconfig9


5. Create a boocli directory under /home/pi  

		mkdir compo
		mkdir save


6. Copy the 3 pieces files to your boocli folder:
* boocli.a
* boocli.sh
* boocli.cfg


