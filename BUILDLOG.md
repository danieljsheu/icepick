# IcePick Build Log

## 02/12/2026
Tool Versions:\
gcc (Ubuntu) version 15.2.0\
git version 2.53.0\
gh (github) version 2.46.0\
cmake version 4.2.3\
Yosys version 0.71+164\
Next Generation Place and Route (Version nextpnr-0.11.1-144-g2b232794)\
Icarus Verilog Parser/Elaborator version 14.0\
openFPGALoader version 1.2.0\

Had a typo when creating hdl, pcb, and doc folder, instead creating a folder called pcb.doc. Fixed by deleting folder and reinitialzing.


## 23/12/2026 - KiCad Getting Start 1 and 2
Learning PCB Fundamentals (KiCad + Altium)

Which check comes between the schematic and the layout?\
1. The Electrical Rules Check (ERC) comes between the schematic and the layout. The check ensures that the schematic functions properly electrically (pin types, connections).

What is the difference between a symbol and a footprint?\
2. A symbol is the drawing of the specified part as it appears in the schematic, whereas the footprint is the copper pad pattern that appears on the board. The symbol is the visual representation of the part during the schematic phase, while the footprint is how the part will sit on the actual PCB.

Which section of the guide covers the Eletrical Rules Check (ERC)?\
3. The PCB design workflow section of the KiCad 10.0 guide covers the ERC.

Created KiCad Practice folder, initialized "getting-started" project folder.
- .kicad_pro holds the project settings
- .kicad_sch holds the schematic
- .kicad_pcb holds the printed circuit board
- A backup folder "getting-started-backups" houses the backups for the project

Cross-testing wires\
Before: Drawing two wires in a cross shape does not mean they are connected in the schematic, because wires are drawn independent of each other and are only connected if joined together.\
After: Initial guess was correct, however because wires were not given specified wire names, using the highlight net treated them as the same  wire type.\

Running ERC Check\
Before: I expect no errors as all the wires are connected and all appropriate values are given to symbols.\
After: There were actually 4 errors and 2 warnings: two errors for the VCC and GND not being driven by output power pins, two errors for R1 and D1 not being connected, and two warnings for unconnected wire endpoints.\

Footprints\
R1 has two pads and has a spacing of 12.70mm between pads. D1 also has two pads but pad 1 is a square pad, indicating the cathode (positive end). BT1 also has two pads and looks like it fits a coin cell battery.

Conclusion
Symbol shortcuts:
| Shortcut | Action |
| :--- | :--- |
| A | Add Symbol |
| P | Place Power Symbol |
| W | Wire | 
| ~ | Highlight Nets |
| L | Add Net Label | 
| R | Rotate part |
| M | Move part |
| Esc | Cancel current tool |
| E | Edit properties of part |
In summary, KiCad's schematic phase is where all the electrical connections are drawn. Symbols are the visual representations of the parts being used and the schematic is how they connect to each other. The ERC (Electrical Rules Check) checks if the schematically works electrically, but cannot detect user-based actions, such as using the wrong resistor.

## 23/12/2026 First Lattice Hardware Checklist 
Five Needs for iCE40\
What voltages does the FPGA need, and which pins does it need it on?\
How is code/Verilog flashed onto the FPGA?\
How is the digital circuit (Verilog) stored when power is lost?\
What type of external clock is needed, if any is needed?\
How does the FPGA connect to GPIO, and what level do they sit at when idle (pullup/pulldown resistors)?\

Where can we find the answers to these?\
Supply Power/Voltage - "Power Supply" pg. 8\
Configuration - "Configuration Considerations" pg. 11\
Order of Supplies - "Layout Recommendations" pg. 17, "Clock Inputs" pg. 14\

| My Question | Section that answers it | Verdict |
|---|---|---|
| Voltages? | Power Supply | Confirmed |
| Verilog Flashing? | Configuration Considerations | Partly |
| Store code? | Configuration Considerations | Partly |
| Clock? | Clock Inputs | Partly |
| GPIO? | sysI/O | Confirmed |

Conclusion\
My initial predictions were pretty spot on, however I missed anticipating the Configuration (design files) and Order that lets the FPGA function. I will have to study the datasheet closer, as the configuration and order specifications are present in the document. One question I hope to answer in a later session is what specific parts are needed to be placed in order to make the FPGA work, and how do I connect them together circuit-wise?

## 23/12/2026 - First commits, drafting spec as a prediction 
Learning Git Fundamentals (Staging Area, Commits)

What does "git commit -m" do, and what does plain "git commit" open?\
1. "git commit" commits the tracked files in the staging area to the current working branch, while "git commit -m" does the same function but lets the user append the commit message inline with the commit command.

What does the output of a commit report about the snapshot it wrote?\
2. The output of a commit report tells the user what files in the staging area were pushed to the branch, and what occurred for those files: whether files were added, modified, deleted, or changed in any way.

What does "git commit -a -m" stage for you, and which files does it skip?\
3. "git commit -a -m" performs the same function as the "git commit -m" command, however it removes the step requiring the user to add files into the staging area with "git add". Using "-a" will stage and commit every tracked file that was changed in some way, and ignore all files specified with ".gitignore". 

## 24/12/2026 - First PCB, KiCad Part 3

Which two types of files does Fabrication Outputs generate?\
Fabrication Outputs generates Gerber files, files that indicate how each layer is built, as will as drill files.

Which sub-section tells you how to draw the board outline on Edge.Cuts?\
The "Drawing a board outline" section indicates how to draw the board outline on Edge.Cuts.

Which sub-section covers the design rules check?\
The "Design rule checking" section covers the design rules check.

KiCad PCB Making\
Because R1 and D1 are through hole components, they sit on the front side of the copper (F.Cu) and have holes running to the back side (B.Cu). BT1 is a surface mount component, so a VIA had to be drawn to connect it to the ground plane on the back side. Nothing was hanging over the board edges.
Uploading into JLCPCB does show the two tracks drawn as well as the VIA track to connect BT1 to the ground plane.

Conclusion\
Ratsnest lines are lines in the PCB editor that show the schematic connections between pins. The Design Rules Check (DRC) is the same as the ERC for schematics, and looks for errors electrical and placement wise. The viewer in JLCPCB and the 3D viewer let me see both sides of the actual pcb, rather than the two-dimensional view the PCB editor had.

## 25/12/2026 Switch to FPGA

What line carries data from the controller to the peripheral?\
The PICO (Peripheral In, Controller Out) or MOSI (Master Out, Slave In) carries data from the controller / master to the peripheral / slave.

What does the chip select line do, and what level is it at during a transfer?\
The chip select line lets the peripheral / slave know when it should wake up and receive / send data back to the controller. The chip select line is held high when no data is sent (active low) and brought low during a transfer.

Why does the controller, and not the peripheral, provide the clock?\
The controller provides the clock signal as SPI transfers data synchronously through the clock, meaning the controller decides when each bit moves. The peripheral does not provide the clock as it simply answers when the clock edge given arrives.

Hexadecimals\
Convert 6B_{16}:\
6 = 0110\
B = 11 = 1011\
6B_{16} = 0110 1011 = 1+2+8+32+64 = 107\

Convert D2_{16}:\
D = 13 = 1101\
2 = 0010\
D2_{16} = 1101 0010 = 2+16+64+128 = 210\

SPI Communication Protocol: If a controller sends a read command to a flash and receives the data back, which lines carry the
The chip select going low? Chip Select (CS)\
The command byte? MOSI\
The returned data? MISO\
The clock edges? SCK or CLK\

If there is no bistream in the flash, then the master will receive no data from the flash as the data received would be nothing.

Order of execution:
(c) Power is applied, and the configuration memory is empty.\
(d) CRESET_B is released.\
(b) The FPGA reads the bitstream from the flash over SPI.\
(a) CDONE goes high.\
(e) The design starts running.\

If a controller reads one byte from flash:\
MOSI sends the command to read\
MISO carries the returned byte\
CLK drives both lines, and is driven by the controller\
CS at the end of the transfer returns to high\

Truth Tables:
Y = !A + B
| AB | Output |
| :--- | :--- |
| 00 | 1 |
| 01 | 1 |
| 10 | 0 |
| 11 | 1 |

Y = A * B for ABCD
| ABCD | Output |
| :--- | :--- |
| 0001 | 0 |
| 0010 | 0 |
| 0011 | 0 |
| 0100 | 0 |
| 0101 | 0 |
| 0110 | 0 |
| 0111 | 0 |
| 1000 | 0 |
| 1001 | 0 |
| 1010 | 0 |
| 1011 | 0 |
| 1100 | 1 |
| 1101 | 1 |
| 1110 | 1 |
| 1111 | 1 |

Flip Flops:
A Lookup Table (LUT) stores Y = A * !B and its output feeds the D input of a flip-flop.
Before a rising clock edge, the inputs are AB = 10, and the flip-flop output was 0. 
Right after the rising clock edge, the inputs are AB = 11.

What is the flip-flop output right after the edge, and after inputs change to AB = 11 before the next rising edge?\
Before the rising edge, the input is 10 meaning Y outputs 1. On the rising clock edge, Q changes from 0 to 1, so right after the clock edge, Q = 1.
After inputs change to 11, Y outputs 0, however there is no rising clock edge so Q does not change. Q = 1.

All questions correct! 5/5 

Conclusion: 
A LUT (Lookup Table) is a type of memory that stores the output of some truth table. A flip-flop is also a type of memory, however it can only change on a specified clock edge (usually rising clock edge). The bitstream is a stream of bits that contains data, information, or commands. The flash is needed for the FPGA as it does not actively store the configuration, meaning it needs an external flash to reassign each cell upon starting up.
SPI (Serial Peripheral Interface) uses four lines, MISO, MOSI, CLK, and CS, with MISO receiving the bitstream from the peripheral, MOSI sending the command to the peripheral, CLK driving the bitstream, and CS indicating when transfer is to start.	

## 25/12/2026 - Git Branching
HEAD: the current commit / position that the user is currently on\
Branch: a pointer to a certain commit. Allows user to test or implement new code without affecting the main codebase.\
Revert: reverts to a previous commit LOCALLY. Specified by ^ (previous commit) and ~# (# specified commits earlier from HEAD)\
Reset: resets remote repo to a previous commit. Specified by ^ (previous commit) and ~# (# specified commits earlier from HEAD)\

