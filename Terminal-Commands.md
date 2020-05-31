# Terminal Commands

The command line interface has been tested with some commonly used client that are: YAT, PuTTY and Microsoft PowerShell.

The "x-Commands" route the input to the UART-API. The "d-Commands" are available on the Terminal only.



## Enter Terminal Mode

To enter the Terminal mode, connect with the Arduino that runs mophapp and type in the command "''", i.e. an apostrophe.

### YAT



### PuTTY



### PowerShell







## Motion Phantom API

The motion phantom application (mophapp) is a software that runs on a Arduino micro controller. The communication runs on the Serial interface. The commands in direction of the phantom are binary and in direction the application in ASCII. 

=> [Serial Interface API](https://github.com/mrstefangrimm/GRIS5A/wiki/UART-API)

## Motion Phantom Command Line (future)

It shall be possible to send commands from a terminal such as xTerm. Currently the terminal can be used to receive/display the phantoms output (which is ASCII and therefore human readable).

The idea currently is that the HEX values from the API commands are used. E.g. 0x23 to receive the software version.



![http://creativecommons.org/licenses/by-sa/4.0/](https://i.creativecommons.org/l/by-sa/4.0/88x31.png "Creative Commons License")