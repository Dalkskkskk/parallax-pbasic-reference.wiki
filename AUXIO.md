# AUXIO

<img width="33" height="33" alt="image" src="https://github.com/user-attachments/assets/296eb465-e7a9-4c42-9719-e41a84ffdbd1" /> (BS2p40)

## Function
Switch from control of main I/O pins to auxiliary I/O pins.

## Quick Facts
|                  | BS2P, BS2pe, and BS2px                                                                                                       |
|------------------|------------------------------------------------------------------------------------------------------------------------------|
| I/O Pin IDs      | 0 - 15 (just like main I/O, but after AUXIO command, all references affect physical pins 21 - 36).                           |
| Special Notes    | Command is accepted by the 24-pin BS2p, BS2pe, and BS2px, but only the 40-pin BS2p40 gives access to the auxiliary I/O pins. |
| Related Commands | MAINIO, IOTERM                                                                                                               |