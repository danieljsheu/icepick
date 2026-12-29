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

Conclusion:\
A LUT (Lookup Table) is a type of memory that stores the output of some truth table. A flip-flop is also a type of memory, however it can only change on a specified clock edge (usually rising clock edge). The bitstream is a stream of bits that contains data, information, or commands. The flash is needed for the FPGA as it does not actively store the configuration, meaning it needs an external flash to reassign each cell upon starting up.
SPI (Serial Peripheral Interface) uses four lines, MISO, MOSI, CLK, and CS, with MISO receiving the bitstream from the peripheral, MOSI sending the command to the peripheral, CLK driving the bitstream, and CS indicating when transfer is to start.	

## 25/12/2026 - Git Branching
HEAD: the current commit / position that the user is currently on\
Branch: a pointer to a certain commit. Allows user to test or implement new code without affecting the main codebase.\
Revert: reverts to a previous commit LOCALLY. Specified by ^ (previous commit) and ~# (# specified commits earlier from HEAD)\
Reset: resets remote repo to a previous commit. Specified by ^ (previous commit) and ~# (# specified commits earlier from HEAD)\

## 26/12/2026 - Datasheets, Packages, Logic Levels, Pull-up/down Resistors

What are the first two sections a datasheet usually contains?\
The first two sections are typically the summary page, with the function, features, and block diagrams, and the pinout.

What does the tutorial say absolute maximum ratings are?\
Absolute maximum ratings are the limits beyond which the part can be damaged. They are essentially the edge of the cliff that the part can take, before suffering permanent damage. The functionality of the device at these conditions is no longer promised.

Name three sections that come after the electrical specification tables.\
The graphs, timing diagrams, application notes, and even ordering information can be found after the electrical specification tables.

W25Q32JV Datasheet Revision: Version J 23/12/2024\
General Description pg. 4\
Features pg. 4\
Package Types and Pin Configurations pg. 5\
Pin Descriptions pg. 9\
BLock Diagram pg. 10\
Functional Descriptions pg. 11\
Status and Configuration Registers pg. 13\
Instructions pg. 21\
Electrical Characteristics pg. 59\
Package Specifications pg. 67\
Ordering Information pg. 78\
Revision History pg. 81\

VCC Absolute Max: -0.6V to 4.6V (pg. 59)\
Recommended Operating Range: 3.0V to 3.6V (FR = 133MHz, fR = 50MHz)\

V_OH = VCC - 0.2\
V_OL = 0.2V\
V_IH = VCC x 0.7\
V_IL = -0.5V\
NM_H = VCC - 0.2 - (VCC x 0.7) = 0.3xVCC - 0.2\
NM_L = -0.5 - 0.2 = -0.7V\

/CS has a pull-up resistor to the supply, and nothing else drives it. Is the chip selected?\
No, the chip is not selected. Since the chip select pin is active low (has / in the /CS) then it is not selected when it is in its idle state of high.

Pinouts:
| Number | Name | Function |
| --- | --- | --- |
| 1 | /CS | Chip Select Input for SPI |
| 2 | DO (IO1) | Data Output (I/O 1)
| 3 | /WP (IO2) | Write Protect Input (I/O 2)
| 4 | GND | Ground |
| 5 | DI (IO 0) | 
| 6 | CLK | Serial Clock Input |
| 7 | /HOLD or /RESET | Hold or Reset Input (I/O 3)
| 8 | VCC | Power Supply |

W25Q32JV Breakdown:\
W25Q: Windbond Serial Flash Family
32J: 32Mbit density
V: 2.7V to 3.6V
SS: 8-pin SOIC 208-mil
I: -40 to 85 °C Operating Range
Q: Green Package

Problems:\
ExampleChip EX-400 has an absolute maximum $V_{CC}$ of $4.0\,\text{V}$ and a recommended range of $2.7\,\text{V}$ to $3.6\,\text{V}$ (example values). (a) Which range do you design to? Write the two voltages. (b) Can you run the part at $3.8\,\text{V}$?\
(a) The range to design to should be 2.7V to 3.6V.\
(b) No, the part cannot be run at 3.8V. Although it is under the absolute maximum of 4V, it is outside the recommended range.\

A part (example values) has $V_{OH}$ min $2.9\,\text{V}$, $V_{IH}$ min $2.3\,\text{V}$, $V_{IL}$ max $1.0\,\text{V}$ and $V_{OL}$ max $0.2\,\text{V}$. Find $NM_H$ and $NM_L$ in $\text{V}$.\
NM_H = 2.9 - 2.3 = 0.6V\
NM_L = 1V - 0.2V = 0.8V\

A $3.3\,\text{V}$ supply feeds a pin through a pull-up resistor. A switch connects the pin to ground. (a) With a $4.7\,\text{k}\Omega$ pull-up, find the current through the switch when it is closed, in $\text{mA}$. (b) Find the current with a $47\,\text{k}\Omega$ pull-up instead, in $\text{mA}$.
I = V / R = 3.3 / 4700 = 0.7 mA\
I = V / R = 3.3 / 47000 = 0.07 mA\

Two $10\,\text{k}\Omega$ resistors, each marked $\pm 1$ percent, form a divider from a $3.3\,\text{V}$ supply. Find the lowest and the highest possible $V_{out}$ at the junction, in $\text{V}$ to two decimal places.
The two resistor values would be 10.1K ohm, 9.9K ohm.
Lowest V_out: 3.3 x 9.9/(10.1 + 9.9) = 1.63V\
Highest V_out: 3.3 x 10.1 / (9.9 + 10.1) = 1.67V\

A sensor module (example values) has a recommended supply of $3.0\,\text{V}$ to $5.0\,\text{V}$. At $5.0\,\text{V}$ its output has $V_{OH}$ min $4.1\,\text{V}$ and $V_{OL}$ max $0.3\,\text{V}$. The next chip has $V_{IH}$ min $3.5\,\text{V}$ and $V_{IL}$ max $1.2\,\text{V}$. (a) Find $NM_H$ and $NM_L$ in $\text{V}$. (b) Can the module drive the chip when it runs at $5.0\,\text{V}$?\
(a) NM_H = 4.1 - 3.5 = 0.6V\
NM_L = 1.2 - 0.3 = 0.9V\
(b) Since the recommended range is 3.0V to 5.0V, the module can drive the chip. Both margins are positive.\

Conclusion:\
Absolute maximum ratings depicts the edge of the cliff that the chip can operate on before suffering permanent damage. Operability and functionality are no longer promised at this point. Recommended operating conditions is the recommended operating ranges that the chip has been tested for. The noise margin formula (NMH = NOH - NIH, NML = NIL - NOL) gives the margin of noise such that the driver and receiver still understand its highs and lows. Essentially the margin of voltage that guarentees that noise does not flip the reading or leave it floating.

## 26/12/2026 -  Rev A Draft of Specifications
Commits contain a snapshot of the files that were in the staging area. For this lesson, the Rev A specifications were committed and pushed. The datasheets were supposed to be pushed as well, however are not going to be pushed to the repo for distribution purposes.\

## 27/12/2026 - Custom Symbol: W25Q32

Which sub-section explains how to add pins on the grid?\
The sub-section "Symbol pins" indicates how to add pins, through the __Add a pin__ button. Using "Insert" will repeat the last action, so you do not need to remake a new pin.

Which sub-section covers drawing the symbol body?\
The "Symbol graphics" sub-section covers how to draw the symbol body. The example covers using the circle and line tools to resemble a switch.

Which section explains library and library table basics?\
The "Library and library table basics" section covers how the libray and library table works. It explains how a library holds symbols or footprints, and how the library table shows each available library.

Symbol Creation: W25Q32\
/CS (Pin 1) - Input as specified on datasheet\
DO(IO1) (Pin 2) - Bidirectional (IO pin)\
/WP(IO2) (Pin 3) - Bidirectional (IO pin)\
GND (Pin 4) - Power Input as specified on datasheet\
DI(IO0) (Pin 5) - Bidiretional (IO pin)\
CLK (Pin 6) - Input as specified on datasheet\
/HOLD(IO3) (Pin 7) - Bidirectional (IO pin)\
VCC (Pin 8) - Power Input as specified on datasheet\

Conclusion:\
The symbol is the schematic representation of the component, while the footprint is the copper pad configuration that the component will be housed on. Assigning a footprint to a symbol is what translates the symbol pin to the copper pad.

## 27/12/2026 - Power Rails and Budgeting

Why does the chip have several rails?\
The chip has several rails as every component runs on different voltages. The core part of the FPGA runs on 1.2V, while the SPI communication needs 3.3V.

What is the power-up order?\ 
The power up order is the order in which rails have to be powered on to ensure the board functions properly. The order for this board will be the 1.2V first (VCC and VCCPLL) then the 3.3V (SPI_VCC, VPP2V5, VCCIO#). EAch must be above 0.5V before the next rail in the sequence starts.

What would you measure first if the board did nothing on the first power-up?\
The first thing would be to measure the 1.2V rail to ensure the core of the FPGA works first. If the 1.2V rail is not properly connected, then every other part of the power-up sequence will not work as intended.


## 27/12/2026 - Configuration Pins

Initial Guesses:\
I expect the FPGA to be the master when SPI_SS_B is held low at power-up, because the flash memory (W25Q32JV) acts as the slave that sends the bitstream.\
I expect a voltmeter on CDONE while CRESET_B is low to read low, because CRESETB is active low, meaning nothing configures and CDONE should not report high as no configuration is sent or finished.\

What level must SPI_SS_B have when configuration starts for the chip to read its own flash?\
SPI_SS_B must be HIGH in order to let the FPGA read its own flash. If held in the wrong way, the FPGA configures as the slave, and never reads any flash so it does not boot on its own.

What does the document say CDONE does after configuration succeeds?\
After configuration succeeds, CDONE must be held HIGH in order for the chip to recognize that configuration is complete.

Which four pins does the document list as the SPI pins?\
IOB34a: SPI_SCK (CLK)\
IOB32a: SPI_SO (MOSI)\
IOB33b: SPI_SI (MISO)\
IOB35b: SPI_SS (/CS)\

Conclusion:\
What do the three configuration pins do?\
CRESET_B: is active low, tells FPGA when to reset.\
CDONE: tells FPGA when configuration is complete.\
SPI_SS_B: is active low, configures FPGA to be controller or peripheral. Is also the /CS pin.\

## 28/12/2026 - W25Q32 Custom Footprint

W25Q32 SOIC-8 Dimensions

| Symbol | Min | Nom | Max | Unit |
| --- | --- | --- | --- | --- |
| e (pitch) | --- | 1.27 BSC | --- | mm |
| H (tip to tip) | 7.7 | 7.9 | 8.1 | mm |
| b (lead width) | 0.35 | 0.42 | 0.48 | mm |
| L (foot length) | 0.5 | 0.65 | 0.8 | mm |
| E (body width) | 5.18 | 5.28 | 5.38 | mm |

Which body width does the drawing show for the package you decoded?\
The body width shows a nominal 5.28mm body width.

What is the lead pitch, and in which table is it stated?\
Lead pitch 1.27mm in the same table.

Does the drawing give a recommended land pattern, and on what page?\
no, the datasheet has no recommended land pattern.

Pad Positions\
y1 = -1.905mm\
y2 = -0.635mm\
y3 = 0.635mm\
y4 = 1.905mm\


## 28/12/2026 iCE40UP5K-SG48 Stock

| Pin Number | What does it hold? |
| --- | --- |
| 1 | VCC_IO2 |
| 2 | IOB_6a |
| 3 | IOB_9b |
| 4 | IOB_8a |
| 5 | VCC (core logic) |
| 6 | IOB_13b |
| 7 | CDONE (SPI Config) |
| 8 | ~{CRESET} (SPI Config) |
| 9 | IOB_16a |
| 10 | IOB_18a |
| 11 | IOB_20a |
| 12 | IOB_22a |
| 13 | IOB_24a |
| 14 | IOB_32a_SPI_SO (SPI MOSI) |
| 15 | IOB_34a_SPI_SCK (SPI CLK) |
| 16 | IOB_35b_SPI_SS (/CS) |
| 17 | IOB_33b_SPI_SI (SPI MISO) |
| 18 | IOB_31b | 
| 19 | IOB_29b |
| 20 | IOB_25b_G3 |
| 21 | IOB_23b |
| 22 | SPI_VCCIO1 (SPI VCC 3.3V) |
| 23 | IOT_37a |
| 24 | VPP_2V5 (Programming 2.5V) |
| 25 | IOT_36b |
| 26 | IOT_39a |
| 27 | IOT_38b |
| 28 | IOT_41a |
| 29 | VCCPLL |
| 30 | VCC |
| 31 | IOT_42b |
| 32 | IOT_43a |
| 33 | VCCIO_0 |
| 34 | IOT_44b |
| 35 | IOT_46b_G0 |
| 36 | IOT_48b |
| 37 | IOT_45a_G1 |
| 38 | IOT_50b | 
| 39 | RGB0 | 
| 40 | RGB1 |
| 41 | RGB2 | 
| 42 | IOT_51a |
| 43 | IOT_49a |
| 44 | IOB_3b_G6 |
| 45 | IOB_5b | 
| 46 | IOB_0a |
| 47 | IOB_2a |
| 48 | IOB_4a |
| 49 | GND |

Fixed symbol overlapping pins 5 and 30 (VCC) and 30 being a passive pin (changed to power input). Double checked all power rail types (Power Input) and SPI pins. 

## 28/12/2026 - Comparing Reference Boards

Questions:\
What are nets and how do they function?\
Nets are essentially how components connect to each other and what for. Each net stops when it connects to a component, however a net can be connected to as many components as you wish. An example is a 3V3 net, indicating that anything on the net is connected to 3V3.

open: What does the VPP_2V5 pin do?\

Aside from a manual delay for the 3V3 rail, how can we design the delay into the board?\
The EN pin of a regulator can be used to enable the regulator. After 1V2 is up, it can feed the EN of the 3V3 regulator. iCEBreaker uses a 10k ohm and 1uF Capacitor straight to 5V to have a ~0.0001s delay, but the enable pin is safer.

open: How can we ensure the flash is compatible with the FPGA?\

## 29/12/2026 QFN-48 Footprint Check

| Symbol | Min | Nom | Max | Unit |
| --- | --- | --- | --- | --- |
| D (body width) | --- | 7.0 | --- | mm |
| e (pitch) | --- | 0.5 | --- | mm |
| b (terminal width) | 0.15 | 0.225 | 0.3 | mm |
| L (terminal length) | 0.35 | 0.4 | 0.45 | mm |
| D2 (exposed pad) | 5.2 | 5.35 | 5.5 | mm |
| E2 (exposed pad) | 5.2 | 5.35 | 5.5 | mm |

Pin 1 rop right from bottom view.

Row spacing: s_d = D - L = 6.6mm

| Pad | Position X | Position Y | Size X | Size Y |
| --- | --- | --- | --- | --- |
| 1 | -3.4375mm | -2.75mm | 0.875mm | 0.25mm |
| 2 | -3.4375mm | -2.25mm | 0.875mm | 0.25mm |
| 36 | 3.4375mm | -2.75mm | 0.875mm | 0.25mm |
| 49 (GND) | 0mm | 0mm | 5.6mm | 5.6mm |

Pitch: -2.25 + 2.75 = 0.5mm
Pad Width: 0.25mm
Pad Length: 0.875mm
Row Spacing: 6.875mm

| Check | Rule | Drawing | Footprint | Result |
| --- | --- | --- | --- | --- |
| Pitch | exactly the same | 0.50 | 0.50 | pass |
| Pad width | at least b, and under 0.5 | 0.225 | 0.25 | pass |
| Pad length | longer than L | L = 0.4 | 0.875 | pass |
| Row spacing | difference no more than (pad length - L) | 7.0 - L = 6.6 | 6.875 | pass |
| Exposed pad size | between min and max of D2 and E2 | D2, E2 = | | |
| Pin 1 | top left, numbers run counterclockwise | top left | top left | pass |
| Exposed pad number | 49, same as the symbol | 49 | 49 | pass |

Stock footprint, all checks pass and will be used.\

## 29/12/2026 FPGA Symbol Cross-check

Ordering Information:\
iCE40UP5k-SG48I\
iCE40UP - FPGA Family
5k - Logic Cell count (5280 cells)
SG48 - Package (48 pin QFN)
I - Industrial

Temperature Grade: IND (−40 °C to +85 °C) Industrial Grade

## 29/12/2026 USB-C Power Entry

Which resistor does the sink place on each CC pin, and where does the other end go?\
The sink pulls both pins to ground by a pull-down resistor. One end is where the cable joins, and the other end is connected to GND.

What is the value of that resistor?\
The resistor has a value of 5.1k ohm.

Why does each CC pin need its own resistor, rather than one for both?\
Connecting both CC pins to one resistor makes two circuits try to live in the same net. Each CC pin needs its own pull-down to recognize that a peripheral has been connected, and its orientation.

USB-C Power in:\
LCSC Part #: C456012\
MPN: TYPE-C 6P\
Datasheet: https://www.lcsc.com/datasheet/C456012.pdf\
https://www.lcsc.com/product-detail/C2765186.html?s_z=n_q_p_USB-C%2520POwer%2520only\

Resettable Polyfuse:\
LCSC Part #: C210831\
MPN: MF-USMF050-2\
Datasheet: https://www.lcsc.com/datasheet/C210831.pdf\
https://www.lcsc.com/product-detail/C210831.html?s_z=s_c_PTC%2520Resettable%2520Fuses\

Added TVS Diode for Voltage Spike protection: was not in previous lessons. Polyfuse protects current spikes, TVS diode for voltage.

TVS Diode:\
LCSC Part #: C3035812\
MPN: SMF5.0A\
Datasheet: https://www.lcsc.com/datasheet/C3035812.pdf\
https://www.lcsc.com/product-detail/C3035812.html?s_z=n_q_C3035812&globalKeyword=C3035812\


Capcitor Values:\
C = It / V = 0.1 * 10^-5 / 0.1 = 10uF\ 
https://jlcpcb.com/partdetail/14236-CL31A106KBHNNNE/C13585\

Resistors:\
https://jlcpcb.com/partdetail/23913-0603WAF5101T5E/C23186\

