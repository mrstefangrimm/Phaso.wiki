# Welcome to the Phantom Software Platform wiki!

The current phantoms are: Marker X-Ray Imaging Phantom (GRIS5A), Liver X-Ray Imaging Phantom (No2) and Lung X-Ray Imaging Phantom (No3).

The software platform supports all phantoms and in different [configurations](https://github.com/mrstefangrimm/GRIS5A/wiki/Configurations).



## Motion Phantom API

The motion phantom application (mophapp) is a software that runs on a Arduino micro controller. The communication runs on the Serial interface. The commands in direction of the phantom are binary and in direction the application in ASCII. 

=> [Serial Interface API](https://github.com/mrstefangrimm/GRIS5A/wiki/UART-API)

## Motion Phantom Command Line (documentation pending)

It shall be possible to send commands from a terminal such as xTerm. Currently the terminal can be used to receive/display the phantoms output (which is ASCII and therefore human readable).

The idea currently is that the HEX values from the API commands are used. E.g. 0x23 to receive the software version.



![http://creativecommons.org/licenses/by-sa/4.0/](https://i.creativecommons.org/l/by-sa/4.0/88x31.png "Creative Commons License")