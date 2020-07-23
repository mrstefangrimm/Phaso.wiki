# Command Line Guide

The command line interface has been tested with some commonly used terminal clients that are: YAT, PuTTY and Microsoft PowerShell.

The "x-Commands" route the input to the UART-API and do not have arguments. The "d-Commands" are available on the Terminal only and have arguments.


## Getting Started

###  Enter Terminal Mode

To enter the Terminal mode, connect with the Arduino that runs mophapp and type in the command **'**, i.e. an apostrophe.

Example:

>**'**
>
>EnterStateTextMode

### Exit Terminal Mode
To leave the Terminal mode, you may reset the micro controller (hard reset) or use the reset command 4B (soft reset)

>**x4B**
>
>

### Example: Compare the software configuration with the data
Enter terminal mode:

> **'**
> 
> EnterStateTextMode

These commands give you the information which software configuration is installed:

>**x23**
>
>|M1.0.1.2|
>
>**x1B**
>
>|L1|

With the command d10 you get the model for which the calibration data in the EEPROM applies:

>**d10 0 1**
>
>1

Exit terminal mode:

>**x4B**
>
>

## d-Commands

### Command: d10 Read EEPROM

Command: d10

Arguments: 

1. address in EEPROM
1. data type (see d-Commands/Data Types) 

Applies to modes: Manual, Preset, Remote, Calibration
Description: Reads the EEPROM and returns the stored data interpreted as the given data type.

Example 1: 

>**d10 0 1**
>
>1

Example 2: 

>**d10 13 4**
>
>150.00

Example 3: 

>**d10 2 5**
>
>Marker m1

### Command: d11 Write EEPROM

Command: d11

Arguments: 

1. address in EEPROM
1. data type (see d-Commands/Data Types) 
1. value

Applies to modes: Manual, Preset, Remote, Calibration
Description: Writes the given value to the EEPROM

Example 1: 

>**d11 0 1 4**
>
>Ok

Example 2: 

>**d11 13 4 150.3**
>
>Ok

Example 3: 

>**d11 2 5 Liver m4**
>
>Ok

### Data Types
1 : uint8
2: uint16
4: float
5: string

## x-Commands

### x13 Free Memory
Command: x13
Applies to modes: Manual, Preset, Remote, Calibration
Description: Returns \|Kn\|, whereas n is the free memory in bytes.

Example: 

>**x13**
>
>|k841|




![http://creativecommons.org/licenses/by-sa/4.0/](https://i.creativecommons.org/l/by-sa/4.0/88x31.png "Creative Commons License")