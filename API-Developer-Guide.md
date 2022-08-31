# API Developer Guide

The communication to the phantom is binary and from the phantom is ASCII.

## Functional Description

### Serial In Binary Message Format

| byte         | word            | ...  | word            |
| ------------ | --------------- | ---- | --------------- |
| Control Byte | position data 0 |      | position data n |

#### Control Byte

| 7 - 3  | 2 - 0 |
| -------- | ------- |
| mode bits | command bits |

#### Command Bits Definition

| 2 | 1 | 0 | Name | Description |
| -- | -- | ---- | ----- | ----- |
| 0    | 0    | 0    | reserved | ignored |
| 0 | 0 | 1 | softdkb | Bits 7 - 3 interpreted as described below. |
| 0 | 1 | 0 | abspos | Bits 7 - 3 interpreted as described below. |
| 0 | 1 | 1 | ext | Extended command, bits 7 - 3 interpreted as extended command. |
| 1 | 0 | 0 | future | not used |
| 1 | 0 | 1 | future | not used |
| 1 | 1 | 0 | future | not used |
| 1 | 1 | 1 | text | Text input (future) |

 

#### SoftDKb

The SoftDBb is an emulation of the GRIS5A DKb control hardware which is built with a 32 bit shift register. The order is as the buttons are wired to the shift registers on the DKb.

| Dec  | Hex  | 7    | 6    | 5    | 4    | 3    | Name | Description        |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ------------------ |
| 161  | A1   | 1    | 0    | 1    | 0    | 0    | FRM  | Mode Remote        |
| 169  | A9   | 1    | 0    | 1    | 0    | 1    | FPS  | Mode Preset        |
| 177  | B1   | 1    | 0    | 1    | 1    | 0    | FMM  | Mode Manual Motion |
| 185  | B9   | 1    | 0    | 1    | 1    | 1    | FCA  | Mode Calibration   |



##### Mode Manual Motion

| Dec | Hex | 7    | 6    | 5    | 4    | 3    | Name GRIS5A | Description GRIS5A     | Name No2 | Desc. No2 | Name N3 | Desc. No3 |
| ------------ | -------------- | ---- | ---- | ---- | ---- | ---- | ---- | ----------------------- | ----------------------- | ----------------------- | ----------------------- | ----------------------- |
| 1            | 01         | 0    | 0    | 0    | 0    | 0    | GAL  | Gating Left step        | GL | ... | GAL | ... |
| 9 | 09 | 0    | 0    | 0    | 0    | 1    | GAT  | Gating Top step         | GT       | ... | GAT | ... |
| 17 | 11 | 0    | 0    | 0    | 1    | 0    | GAB  | Gating Bottom step      | GB   | ...  | GAB  | ...  |
| 25 | 19 | 0    | 0    | 0    | 1    | 1    | GAR  | Gating Right step       | GR  | ...   | GAR   | ...   |
| 33 | 21 | 0    | 0    | 1    | 0    | 0    | FP7  | step size 7             | -           | -            | -           | -           |
| 41 | 29 | 0    | 0    | 1    | 0    | 1    | FP6  | step size 6             | -           | -            | -           | -           |
| 49 | 31 | 0    | 0    | 1    | 1    | 0    | FP5  | step size 5             | -            | -            | -           | -           |
| 57 | 39 | 0    | 0    | 1    | 1    | 1    | FP8  | step size 8             | -            | -            | -           | -           |
| 65 | 41 | 0    | 1    | 0    | 0    | 0    | RLB  | Right Lower Bottom step | RB | Right Bottom | LOB | Lower Bottom |
| 73 | 49 | 0    | 1    | 0    | 0    | 1    | RLR  | Right Lower Right step  | RR | Right Right | LOR | Lower Right |
| 81 | 51 | 0    | 1    | 0    | 1    | 0    | RLL  | Right Lower Left step   | RL | Right Left | LOL | Lower Left |
| 89 | 59 | 0    | 1    | 0    | 1    | 1    | RLT  | Right Lower Top step    | RT  | Right Top | LOT | Lower Top |
| 97 | 61 | 0    | 1    | 1    | 0    | 0    | RUR  | Right Upper Right step  | - | - | - | - |
| 105 | 69 | 0    | 1    | 1    | 0    | 1    | RUL  | Right Upper Left step   | - | - | - | - |
| 113 | 71 | 0    | 1    | 1    | 1    | 0    | RUT  | Right Upper Top step    | - | - | - | - |
| 121 | 79 | 0    | 1    | 1    | 1    | 1    | RUB  | Right Upper Bottom step | - | - | - | - |
| 129 | 81 | 1    | 0    | 0    | 0    | 0    | FP4  | step size 4             | -            | -            | -           | -           |
| 137 | 89 | 1    | 0    | 0    | 0    | 1    | FP3  | step size 3             | -            | -            | -           | -           |
| 145 | 91 | 1    | 0    | 0    | 1    | 0    | FP2  | step size 2             | -            | -            | -           | -           |
| 153 | 99 | 1    | 0    | 0    | 1    | 1    | FP1  | step size 1             | -            | -            | -           | -           |
| 161 | A1 | 1    | 0    | 1    | 0    | 0    | FRM  | Mode Remote             | -            | -            | -           | -           |
| 169 | A9 | 1    | 0    | 1    | 0    | 1    | FPS  | Mode Preset             | -           | -            | -           | -           |
| 193 | C1 | 1    | 1    | 0    | 0    | 0    | LLB  | Left Lower Bottom step  | LB    | Left Bottom | UPB | Upper Bottom |
| 201 | C9 | 1    | 1    | 0    | 0    | 1    | LLR  | Left Lower Right step  | LR      | Left Right | UPR | Upper Right |
| 209 | D1 | 1    | 1    | 0    | 1    | 0    | LLL  | Left Lower Left step    | LL       | Left Left | UPL | Upper Left |
| 217 | D9 | 1    | 1    | 0    | 1    | 1    | LLT  | Left Lower Top step   | LT        | Left Top | UPT | Upper Top |
| 225 | E1 | 1    | 1    | 1    | 0    | 0    | LUR  | Left Upper Right step   | - | - | - | - |
| 233 | E9 | 1    | 1    | 1    | 0    | 1    | LUL  | Left Upper Left step    | - | - | - | - |
| 241 | F1 | 1    | 1    | 1    | 1    | 0    | LUT  | Left Upper Top step     | - | -  | - | - |
| 249 | F9 | 1    | 1    | 1    | 1    | 1    | LUB  | Left Upper Bottom step  | - | - | - | - |

Legend: "-" : not used, "..." as already defined

##### Mode Preset

| Dec | Hex | 7   | 6   | 5   | 4   | 3   | Name | Description        |
| ------------ | -------------- | ---- | ---- | ---- | ---- | ---- | ---- | ------------------ |
| 33 | 21 | 0    | 0    | 1    | 0    | 0    | FP7  | Preset 7           |
| 41 | 29 | 0    | 0    | 1    | 0    | 1    | FP6  | Preset 6           |
| 49 | 31 | 0    | 0    | 1    | 1    | 0    | FP5  | Preset 5           |
| 57 | 39 | 0    | 0    | 1    | 1    | 1    | FP8  | Preset 8           |
| 129 | 81 | 1    | 0    | 0    | 0    | 0    | FP4  | Preset 4           |
| 137 | 89 | 1    | 0    | 0    | 0    | 1    | FP3  | Preset 3           |
| 145 | 91 | 1    | 0    | 0    | 1    | 0    | FP2  | Preset 2           |
| 153 | 99 | 1    | 0    | 0    | 1    | 1    | FP1  | Preset 1           |
| 161 | A1 | 1    | 0    | 1    | 0    | 0    | FRM  | Mode Remote        |
| 177 | B1 | 1    | 0    | 1    | 1    | 0    | FMM  | Mode Manual Motion |

##### Mode Remote

| Dec | Hex | 7   | 6   | 5   | 4   | 3   | Name | Description        |
| ------------ | -------------- | ---- | ---- | ---- | ---- | ---- | ---- | ------------------ |
| 169 | A9 | 1    | 0    | 1    | 0    | 1    | FPS  | Mode Preset        |
| 177 | B1 | 1    | 0    | 1    | 1    | 0    | FMM  | Mode Manual Motion |
| 185 | B9 | 1    | 0    | 1    | 1    | 1    | FCA  | Mode Calibration   |

##### Mode Calibration

| Dec  | Hex  | 7    | 6    | 5    | 4    | 3    | Name GRIS5A | Description GRIS5A      | Name No2 | Desc. No2    | Name No3 | Desc. No3    |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- | ----------- | ----------------------- | -------- | ------------ | -------- | ------------ |
| 1    | 01   | 0    | 0    | 0    | 0    | 0    | GAL         | Gating Left step        | GL       | ...          | GAL      | ...          |
| 9    | 09   | 0    | 0    | 0    | 0    | 1    | GAT         | Gating Top step         | GT       | ...          | GAT      | ...          |
| 17   | 11   | 0    | 0    | 0    | 1    | 0    | GAB         | Gating Bottom step      | GB       | ...          | GAB      | ...          |
| 25   | 19   | 0    | 0    | 0    | 1    | 1    | GAR         | Gating Right step       | GR       | ...          | GAR      | ...          |
| 33   | 21   | 0    | 0    | 1    | 0    | 0    | FP7         | step size 7             | -        | -            | -        | -            |
| 41   | 29   | 0    | 0    | 1    | 0    | 1    | FP6         | step size 6             | -        | -            | -        | -            |
| 49   | 31   | 0    | 0    | 1    | 1    | 0    | FP5         | step size 5             | -        | -            | -        | -            |
| 57   | 39   | 0    | 0    | 1    | 1    | 1    | FP8         | step size 8             | -        | -            | -        | -            |
| 65   | 41   | 0    | 1    | 0    | 0    | 0    | RLB         | Right Lower Bottom step | RB       | Right Bottom | LOB      | Lower Bottom |
| 73   | 49   | 0    | 1    | 0    | 0    | 1    | RLR         | Right Lower Right step  | RR       | Right Right  | LOR      | Lower Right  |
| 81   | 51   | 0    | 1    | 0    | 1    | 0    | RLL         | Right Lower Left step   | RL       | Right Left   | LOL      | Lower Left   |
| 89   | 59   | 0    | 1    | 0    | 1    | 1    | RLT         | Right Lower Top step    | RT       | Right Top    | LOT      | Lower Top    |
| 97   | 61   | 0    | 1    | 1    | 0    | 0    | RUR         | Right Upper Right step  | -        | -            | -        | -            |
| 105  | 69   | 0    | 1    | 1    | 0    | 1    | RUL         | Right Upper Left step   | -        | -            | -        | -            |
| 113  | 71   | 0    | 1    | 1    | 1    | 0    | RUT         | Right Upper Top step    | -        | -            | -        | -            |
| 121  | 79   | 0    | 1    | 1    | 1    | 1    | RUB         | Right Upper Bottom step | -        | -            | -        | -            |
| 129  | 81   | 1    | 0    | 0    | 0    | 0    | FP4         | step size 4             | -        | -            | -        | -            |
| 137  | 89   | 1    | 0    | 0    | 0    | 1    | FP3         | step size 3             | -        | -            | -        | -            |
| 145  | 91   | 1    | 0    | 0    | 1    | 0    | FP2         | step size 2             | -        | -            | -        | -            |
| 153  | 99   | 1    | 0    | 0    | 1    | 1    | FP1         | step size 1             | -        | -            | -        | -            |
| 193  | C1   | 1    | 1    | 0    | 0    | 0    | LLB         | Left Lower Bottom step  | LB       | Left Bottom  | UPB      | Upper Bottom |
| 201  | C9   | 1    | 1    | 0    | 0    | 1    | LLR         | Left Lower Right step   | LR       | Left Right   | UPT      | Upper Right  |
| 209  | D1   | 1    | 1    | 0    | 1    | 0    | LLL         | Left Lower Left step    | LL       | Left Left    | UPL      | Upper Left   |
| 217  | D9   | 1    | 1    | 0    | 1    | 1    | LLT         | Left Lower Top step     | LT       | Left Top     | UPT      | Upper Top    |
| 225  | E1   | 1    | 1    | 1    | 0    | 0    | LUR         | Left Upper Right step   | -        | -            | -        | -            |
| 233  | E9   | 1    | 1    | 1    | 0    | 1    | LUL         | Left Upper Left step    | -        | -            | -        | -            |
| 241  | F1   | 1    | 1    | 1    | 1    | 0    | LUT         | Left Upper Top step     | -        | -            | -        | -            |
| 249  | F9   | 1    | 1    | 1    | 1    | 1    | LUB         | Left Upper Bottom step  | -        | -            | -        | -            |

Legend: "-" : not used, "..." as already defined



#### Absolute Position

| Dec      | Hex     | 7 - 3  | 2    | 1    | 0    | Name  | Description                          |
| -------- | ------- | ------ | ---- | ---- | ---- | ----- | ------------------------------------ |
| 2,...,95 | 2,..,5F | 0 - 31 | 0    | 1    | 0    | count | Number of position data words (0-31) |

##### Position Data Word

| 15 - 8   | 7 - 4     | 3 - 0        |
| -------- | --------- | ------------ |
| position | step size | servo number |



#### Extended Command

| Dec  | Hex  | 7    | 6    | 5    | 4    | 3    | Name | Description        |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ------------------ |
| 11 | 0B | 0    | 0    | 0    | 0   | 1    | sync | Returns "Synced". |
| 19 | 13 | 0 | 0 | 0 | 1 | 0 | freemem | Returns \|Kn\|, whereas n is the free memory in bytes. |
| 27 | 1B | 0 | 0 | 0 | 1 | 1 | model | Returns \|Ln\|, whereas n  is the model type. |
| 35 | 23 | 0 | 0 | 1 | 0 | 0 | version | Returns \|Mx.y.z\|, whereas x.y.z is the version. |
| 43 | 2B | 0 | 0 | 1 | 0 | 1 | get data | Returns \|Na,b,n1,n2,...\| |
| 51 | 33 | 0 | 0 | 1 | 1 | 0 | put data | Reads the device data from the Serial interface |
| 59 | 3B | 0 | 0 | 1 | 1 | 1 | startstream | Starts the stream of position data on the Serial interface |
| 67 | 43 | 0 | 1 | 0 | 0 | 0 | stopstream | Stops the stream of position data on the Serial interface |
| 75 | 4B | 0 | 1 | 0 | 0 | 1 | reset | Reset (restarts) the software |



### Serial Out Plain Text Message Format

The reserved message delimiting character is '|'. Text between two '|' is a command, otherwise the output is plain text.

| word          | n bytes |
| ------------- | ------- |
| Control Bytes | text    |

#### Control Bytes

| byte 0       | byte 1       |
| ------------ | ------------ |
| Content Type | Command Char |

#### Control Bytes Definition

| char | char         | char array[0..3] | char | Name | Description                               |
| ---- | ------------ | ---------------- | ---- | ---- | ----------------------------------------- |
| '\|' | Command Char | body             | '\|' | cmd  | As described below                        |
| else |              |                  |      | text | stream of characters until the next '\|'. |

#### Command Char Definition

| Command Char | Name        | Description                                                  |
| ------------ | ----------- | ------------------------------------------------------------ |
| 'A' - 'F'    | Position    | Servo No: 'A' = 0, 'B' = 1, ..., 'F' = 15. The message body contains the servo position. |
| 'G'          | FMM         | Mode Manual Motion. The message body is empty.               |
| 'H'          | FPS         | Mode Preset. The message body is empty.                      |
| 'I'          | FRM         | Mode Remote. The message body is empty.                      |
| 'J'          | FCA         | Mode Calibration. The message body is empty.                 |
| 'K'          | freemem     | Free memory. The message body contains the free memory in bytes. |
| 'L'          | model       | 1 : GRIS5A with DKb, 2, 3 : GRIS5A w/o DKb, 4 : No2, 5 : No3 |
| 'M'          | version     | e.g. 1.1.0.2                                                 |
| 'N'          | device data | Lists the device data stored in the EEPROM                   |



![http://creativecommons.org/licenses/by-sa/4.0/](https://i.creativecommons.org/l/by-sa/4.0/88x31.png "Creative Commons License")

