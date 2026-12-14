# ♟️ Wizard Chess (V1)
<img width="3144" height="4192" alt="IMG_7093 Copy" src="https://github.com/user-attachments/assets/8cb4c4c9-dc9a-4b55-9608-4a1fc0e77a8e" />

## 🧩 Problem Statement
Many chess players like the feel of playing on a physical board, but they also like how digital games can track their moves for analysis and sharing. Wizard Chess is an open-source project that strives to meet these preferences with a physical chessboard that can record the pieces, positions, and movements of a chess game. 

## 🎯 Summary
This project combines the experience of playing on a physical chessboard with some of the advantages of a digital chess game. Using shift registers, hall effect sensors, and magnets. Wizard Chess senses where pieces are on the squares and records that information. Using other open-source chess libraries, the board is able to detect and record moves. When an illegal move is made, the board alerts the player on the display screens. Display screens also display a clock that players can adjust the time limit of, as well as stop and start with buttons on their side of the board. It is built by students of the [Open Source Hardware Enterprise (oshe.io) 
](https://openhardware.eit.mtu.edu/) at Michigan Technological University.

**Project state: functional prototype (Fall 2026).** The chessboard is almost fully functional, but still has a few quirks here and there. Check out the [What's missing from the project](#-what's-missing-from-the-project-) section to learn more.

### What V1 does (as of Fall 2026)
| **Subsystem** | **Capabilities**|
|---|---|
| Sensors | Can detect a range of 0.3 to 0.4 inches from the center of the square. |
| User Interface | Gives user options for timers or no timer at all. Displays the board layout on the screen. Alerts user of an illegal move and shows them how to reset the board. Tells user which player's turn it is. Displays check and checkmate messages. Displays winner/looser screen. |
|Software| Uses OLED_I2C V2.10 & HTCW_Chess for the display and (incomplete) move checking.|

## 💻 Getting Started
### 🧱 Bill of Materials (BOM)

| **Part Type** | **Part Name** | **Quantity** |
|---|---|---|
| ESP32 | ESP32-devkit-v1 | 1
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
| Jumper Ribbon Cables | 240pcs Dupont Wire Kit, 10cm and 20cm Jumper Cables, 40-Pin M-F/M-M/F-F, Breadboard Jumper Ribbon Cables Kit | 1 |


For more information like cost and store links, look at: [Bill_of_Materials.txt](<Project Materials & Instructions/Bill_of_Materials.txt>)

### 🔧 Tools Used
| **Tool** |
|---|
| 3D Printer |
| Soldering Iron |
| Wire Stripper |
| Allen Key Set |
| Drill w/Drill Bits |

### 📑 Documentation
| **Start here** | **Link**|
|---|---|
| **README** | (You are already here!) |
| Bill of Materials | [Link](<Project Materials & Instructions/Bill_of_Materials.txt>) |
| Tool Requirements | [Link](<Project Materials & Instructions/Tool_Requirements.txt>) |
| Datasheets | [Link](<Datasheets>) |
| CAD | [Link](<Chessboard CAD>) |
| KiCad | [Link](<Chessboard KiCad>) |
| Assembly Documentation | [Link](<Project Materials & Instructions/Assembly Documentation.pdf>) |
| Testing | [Link](<Testing>) |
| Prototype | [Link](<prototype>) |

### 🧭 Repository Navigation
| **Folder** | **Contents** |
|---|---|
| [Chessboard CAD](<Chessboard CAD>) | STL files for all needed CAD pieces and link to editable CAD model |
| [Chessboard KiCAD](<Chessboard KiCAD>) | Wiring diagram and prototype pcb board layout |
| [Datasheets](<Datasheets>) | Datasheets for all sensors and electrical compoenents |
| [Project Materials & Instructions](<Project Materials & Instructions>) | Assembly documentation, tool requirements, and bill of materials |
| [Testing](<Testing>) | Test code for chess library and sensors |
| [Prototype](<prototype>) | Final code for the functional prototype. Install using the Arduino IDE after downloading and installing OLED_I2C V2.10 |

<img width="566" height="562" alt="Screenshot 2026-12-07 144449" src="https://github.com/user-attachments/assets/98a6c681-d1c6-4228-afe6-057e6bd2500c" />


## ⚠️ What's missing from the project
The functional prototype still has a couple of bugs that are to be worked on in Spring 2027. With the current chess engine, certain check and checkmate combinations are not recognized. Some more advanced common chess moves like castling are not recognized. These complications may cause the game to break or may require players to take back the moves that were made. The current push buttons move from the bottom, which can make assembly and sometimes gameplay a little tricky. Even though there are PCB board designs in the repository, this project has not yet incorporated a PCB board into the design. The move-checking engine has a few issues and is not completely functional. We will switch to a different library (one from OpenChess) next semester.

## 👥 Team
Current team (Fall 2026, V1): Emma A, Devon F, Nathaniel V, and Lily V.

## 📚 References
[1]Concept-Bytes, “OpenChess - a Smart Chess Board You Can Build at Home!,” GitHub. Accessed: Dec. 05, 2026. [Online]. Available: https://github.com/joojoooo/OpenChess

[2]Rinky-Dink Electronics, Henning Karlsen, “OLED_I2C - Rinky-Dink Electronics,” Rinky-Dink Electronics. Accessed: Dec. 05, 2026. [Online]. Available: http://rinkydinkelectronics.com/library.php?id=79

[3]GitHub, “A Chess Engine in C,” GitHub repository codewitch-honey-crisis/htcw_chess. Accessed: Dec. 05, 2026. [Online]. Available: https://github.com/codewitch-honey-crisis/htcw_chess

## License
This project including design files, source code, and more is licensed under [GNU Public License v3.0](<LICENSE>)
Original code from HTCW_Chess is licensed under the [MIT License](<prototype/htcw_chess/LICENSE>).
  
