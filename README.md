# Wizard Chess (V1)
<img width="2880" height="2160" alt="FullChess" src="https://github.com/user-attachments/assets/5a681b99-be63-4e84-8000-74ec65a59413" />

## Summary
Wizaard Chess is an open source chessboard that aims to have a physical chessboard that can record the pieces, positions, and movements of a chess game. This project combines the experience of playing on a physical chessboard with some of the advantages of a digital chess game. Using shift registers, hall effect sensors, and magnets Wizard Chess senses where pieces are on the squares and records that information. Using other open source chess libraries the board is able to detect and record moves. When an illegal move is made the board alerts the player on the display screens. Display screens also display a clock that players can adjust the time limit of as well as stop and start with buttons on their side of the board. It is built by students of the [Open Source Hardaware Enterprise (oshe.io) 
](https://openhardware.eit.mtu.edu/) at Michigan Technological University.

**Project state: functional prototype (Fall 2026).** The chessboard is almost fully functional, but still has a few quirks here and there. Check out the [What's missing from the project](#-what's-missing-from-the-project-) section to learn more.

### What V1 does (as of Fall 2026)
Add table about reading stuff and piece reading capabilities

## Getting Started
### Bill of Materials (BOM)

| **Part Type** | **Part Name** | **Quantity** |
|---|---|---|
| Hall Effect Sensors | DRV5032FALPGM | 64 |
| PISO Shift Registers | SN74HC165 | 8 |
| Magnets | 50 Neodymium Magnet | 32 |
| OLED Displays | 5 Hosyond 0.96" OLEDs | 4 |
| Push Buttons | D6R90 F2 LFS | 5 |
| Large Bolts | M5x15 Bolts | 4 |
| Large Nuts | M5 Nuts | 4 |
| Small Bolts | M2 Bolts | 4 |
| Small Nuts | M2 Nuts | 4 |
| Super Glue | Gorilla Glue | 1 |
| Bread Board | Bread Board | 1 |
| Jumper Ribon Cables | 240pcs Dupont Wire Kit, 10cm and 20cm Jumper Cables, 40-Pin M-F/M-M/F-F, Breadboard Jumper Ribbon Cables Kit | 1 |


For more information like cost and store links look at: [Bill_of_Materials.txt](<Project Materials & Instructions/Bill_of_Materials.txt>)

### Tools Used
| **Tool** |
|---|
| 3D Printer |
| Soldering Iron |
| Wire Stripper |
| Allen Key Set |
| Drill w/Drill Bits |

### Documentation
| **Start here** | **Link**|
|---|---|
| **README** | (You are already here!) |
| Bill of Materials | Link |
| Tool Requirements | Link |
| Datasheets | Link |
| CAD | Link |
| KiCad | Link |
| Assembly Documentation | Link |
| Testing | Link |

### Repository Navigation
| **Folder** | **Contents** |
|---|---|
| [Chessboard CAD](<Chessboard CAD>) | STL files for all needed CAD pieces and link to editable CAD model |
| [Chessboard KiCAD](<Chessboard KiCAD>) | Wiring diagram and prototype pcb board layout |
| [Datasheets](<Datasheets>) | Datasheets for all sensors and electrical compoenents |
| [Project Materials & Instructions](<Project Materials & Instructions>) | Assembly documentation, tool requirements, and bill of materials |
| [Testing](<Testing>) | Test code for chess library and sensors |
| [prototpye](<prototype>) | |

First navigate to the Project Materials & Instructions. This will show the bill of materials for the project. Listed in it is all if the parts that were used in the project, as well as the amount needed for each part, the cost, and link to purchase the part for yourself! Also under this section will be the Assembly Documentation.  To find the CAD files navigate to the Chessboard CAD folder. In there will be a file called LinkToCAD.txt. The link in the document will take you to an onshape file that can be copied. This file contains the full CAD for the project! Next, find the Chess Board KiCAD. This is the schematic for the board and will tell you how the electronics are supposed to be connected. Once you are ready for testing, there are files for tetsting the shift registers on their own, testing the shift registers with the hall effect sensors, and testing the chess library.


## What's missing from the project

## Team
Current team (Fall 2026, V1): Emma A, Devon F, Nathaniel V, and Lily V.

## References
[1]Concept-Bytes, “OpenChess - a Smart Chess Board You Can Build at Home!,” GitHub. Accessed: Dec. 05, 2026. [Online]. Available: https://github.com/joojoooo/OpenChess

[2]Rinky-Dink Electronics, Henning Karlsen, “OLED_I2C - Rinky-Dink Electronics,” Rinky-Dink Electronics. Accessed: Dec. 05, 2026. [Online]. Available: http://rinkydinkelectronics.com/library.php?id=79

[3]GitHub, “A Chess Engine in C,” GitHub repository codewitch-honey-crisis/htcw_chess. Accessed: Dec. 05, 2026. [Online]. Available: https://github.com/codewitch-honey-crisis/htcw_chess
