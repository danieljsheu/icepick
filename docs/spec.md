# Specifications

| Block | Implementation | Why |
|---|---|---|
| FPGA | iCE40UP5K-SG48I QFN-48, 0.5 mm pitch | 5280 LUTs, 128 kbit BRAM, 1 Mbit SPRAM: enough for a RISC-V core with real memory. |
| Power in | USB-C receptacle, 5.1 kΩ on CC1 and CC2, 500 mA resettable fuse | Power only. Without the two resistors, a charger may refuse to supply 5 V. |
| 3.3 V rail | LDO, SOT-23-5, ≥300 mA, with an enable pin that switches on well below 1.2 V | Feeds SPI_VCC, VPP_2V5, VCCIO_0/2, the flash, and everything on the headers. |
| 1.2 V rail | LDO, SOT-23-5, ≥200 mA | FPGA core (VCC) and PLL (VCCPLL). Comes up first. |
| Config memory | W25Q32JVSSIQ SOIC-8, 32 Mbit QSPI | Holds the bitstream so the board boots standalone, with room for firmware images later. |
| Clock | 12 MHz oscillator module, 3.2×2.5 mm, 3.3 V CMOS output, on pin 35. Internal 48 MHz HFOSC as the fallback. | The internal oscillator is only ±10 %, too loose for a dependable UART. Pin 35 matches iCEBreaker, so its examples port easily. |
| Programming | 2×5, 2.54 mm header: 3V3, GND, SCK, MOSI, MISO, SS, CRESET_B, CDONE | External FT232H-based programmer. No USB controller on the board. |
| Expansion | 2 × PMOD (2×6, 2.54 mm) and one 0.1 in breakout row | PMOD is a common FPGA connector standard, so ready-made modules plug straight in. |
| Indicators | 3 discrete LEDs, 1 RGB LED on the UP5K's constant-current driver, 1 user button, 1 reset button (CRESET_B) | Shows that the board works, and gives you input and reset. |
| Test points | 5V, 3V3, 1V2, CRESET_B, CDONE, 2 × GND | A board you cannot probe is a board you cannot debug. |
| Mechanical | about 55 × 40 mm, 4 × M2 mounting holes, 1.6 mm FR4, 1 oz copper | Under 100 × 100 mm keeps you in the cheapest fabrication tier. |



26/12/2026 - What was missing in the initial guess?

3.3V and 1.2V rail were treated as Converter, as different components needed different voltages (wrong block naming)\
Programming was treated as Compiler, as Verilog needed to be translated from code into machine code that the FPGA can understand\
Expansion was missing, and instead was treated as I/O pins for peripherals\
Indicators was missing, should be used to indicate board state\
Test points were missing, instead had UART as debugging interface\
Mechanical was missing, should just be the board itself\

## Power Rails

| Rail | Min | Nominal | Max | Unit | What it powers | Page | Pin Numbers |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VCC | 1.14 | 1.2 | 1.26 | V | Core Supply Voltage | 29 | 5 and 30 |
| VCCPLL | 1.14 | 1.2 | 1.26 | V | PLL Supply Voltage | 29 | 29 |
| SPI_VCCIO1 | 1.2 | 1.8 to 3.3 | 3.46 | V | I/O Driver Supply Voltage (SPI) | 29 | 22 |
| VCCIO_0 | 1.2 | 1.8 to 3.3 | 3.46 | V | I/O Driver Supply Voltage | 29 | 33 |
| VCCIO_2 | 1.2 | 1.8 to 3.3 | 3.46 | V | I/O Driver Supply Voltage | 29 | 1 |
| VPP_2V5 | 2.3 | 2.5 to 3.3 | 3.46 | V | Programming and Operating Supply Voltage (Master SPI Configuration) | 29 | 24 |

Pulled from FPGA-DS-02008

## Power-Up Sequence

1. VCC and VCCPLL
2. SPI_VCC
3. VPP_2V5

The voltage rail sequence is
1. 1.2V (VCC and VCCPLL)
2. 3.3V (SPI_VCC, VPP2V5, VCCIO#)

A supply counts as up at a minimum of 0.5V. This must be met before any subsequent powering following the sequence.

## Decoupling
| Rail | Capacitor values and counts | Page |
| VCC | 4.7 µF + 100 nF per pin | 8 |
| VCCPLL | 100 Ω + 4.7 µF + 100 nF per pin | 8 |
| SPI_VCCIO1 | 4.7 µF + 100 nF per pin | 8 |
| VCCIO_0 | 4.7 µF + 100 nF per pin | 8 |
| VCCIO_2 | 4.7 µF + 100 nF per pin | 8 |
| VPP_2V5 | 4.7 µF + 100 nF per pin | 8 |

The VCCPLL has an 100Ω resistor in series to the 1.2V rail, and a 4.7 µF and 100 nF per pin in parallel. The document notes that the GNDPLL should not be connected to the board's system ground, except when a particular iCE40 device does not have a dedicated GNDPLL pin. Even if PLL is not utilized, the filter should remain.

## Current Budget

| Rail | Consumer | Current | Max or typ | Kind of number | Page |
|---|---|---|---|---|---|
| 1.2V | FPGA core | 15 mA | max | estimate (12 mA typ startup peak) | 32 |
| 3.3V | FPGA I/O, SPI, VPP | 15 mA | max | estimate (13.5 mA typ startup peak) | 32 |
| 3.3V | Flash | 25 mA | max | datasheet | 61 |
| 3.3V | Oscillator | 10 mA | max | estimate | N/A |
| 3.3V | User LEDs (3 x 2 mA) | 6 mA | max | estimate | N/A |
| 3.3V | RGB LED (3 x 4 mA) | 12 mA | max | estimate | 27 |
| 3.3V | Power LED | 1 mA | max | estimate | N/A |

Using a 25% margin:\
I_1.2 = 15 * 1.25 = 19mA\
I_3.3 = 69 * 1.25 = 86mA\

The least trusted estimate in the budget is FPGA I/O, SPI, VPP. The SPI_VCCIO1 already takes up 9mA peak current on startup, which means it does not account for the clock or logic running.\

Total from 5 V: about 105 mA for the board, plus 200 mA allowed for two PMODs, about 305 mA.\
Fuse: 500 mA hold. It must be above the total, and the rest is margin for heat.\

## Configuration Pins

| Pin name | What it does | Driven by (normal operation) | Driven by (during programming) | Termination | Reason | Pin Number |
| --- | --- | --- | --- | --- | --- | --- |
| CRESET_B | Reset/indicate configuration start | none | Programmer | pull-up | CRESET must be active low (high when idle) | 8 |
| CDONE | Indicate when configuration finishes | FPGA | FPGA | pull-up | CDONE is open-drain, so it needs a pull-up | 7 |
| SPI_SS_B | Set FPGA state (master/slave) / /CS | FPGA | Programmer | pull-up | FPGA is controller/master only if pin is high during config | 16 |
| SPI_SCK | I/O Clock | FPGA  | Programmer | pull-up | Keep clock cycle steady (recommended by datasheet) | 15 |
| SPI_SI | SPI Input | Flash | Flash | none | connected to flash | 17 |
| SPI_SO | SPI Output | FPGA | Programmer | none | connected to flash | 14 |
| RGB LED | Indicator LED | FPGA | None | --- | --- | 39, 40, 41 |
| 12 MHz Clock | Clock | Oscillator | Oscillator | --- | --- | 35 |

## Reference Comparison

| Row | Lattice | iCEBreaker | Agree? | IcePick | Why |
| --- | --- | --- | --- | --- | --- |
| Input power | Mini USB-B, 5V | USB-C, 5V | no | USB-C, 5V | Follows iCEBreaker, USB-C more commonplace now |
| 1.2 V regulator | LT3030 (Linear, dual output), | Linear, Input (5V), Output (3V3) | no | Separate regulators | Follows iCEBreaker |
| 3.3 V regulator | LT3030 (Linear, dual output), | Linear, Input (5V), Output (1V2) | no | Separate regulators | Follows iCEBreaker |
| Sequencing | nothing | 1V2 then 3V3, 10k ohm + 1uF  on EN 3V3, timed delay from 5V | no | 10k ohm R + enable | own choice, 10k ohm hardware delay + on input guarentee sequence order is followed |
| VPP_2V5 | CDSU4148 Diode | 3V3 net with connector | no | 3V3 directly | own choice, booting straight from flash so no diode is needed |
| VCCPLL filter | 10uF + 100nF in parallel with GND divide, 100ohm R | 100ohm R, with 10uF + 100nF in parallel with GND divide | yes | 100ohm, 10uF + 100nF in parallel | Follows both, as specified in datasheet |
| CRESET_B | 10k ohm to 3V3, switch to GND | iCE_CRESET net, 10k ohm to 3V3, switch to GND | yes | 10k ohm to 3V3 + switch | Follows both |
| CDONE | 2k2 ohm to 3V3, Green indicator LED | iCE_CDONE net, 2k2 ohm to 3V3, Blue indicator LED | yes | 2k2 ohm to 3V3 | Follows both, remove LED to avoid voltage sag |
| SPI_SS_B | 10k ohm pull-up to 3V3 | 10k ohm pull-up to 3V3 | yes | 10k ohm pull-up to 3V3 | follows both, by pin configs must be high at reset |
| Flash part | N25Q032A13ESC40F | W25Q128JV-DTR | no | W25Q32 | own choice, 32Mbit is plenty for this design and cheap |
| Clock source | 12MHz Oscillator (FTDI_CLK) | 12MHz Oscillator (FTDI_CLK) | yes | 12MHz | Follows both, to pin 35 |
| Programming interface | FT2232H FTDI | FT2232H FTDI | yes | 2x5 header External Programmer | Own choice, removing USB data makes board simpler and cheaper |

## Decision Records

| Context | Options | Choice | Why |
| --- | --- | --- | --- |
| Runs from 5V battery | Linear / Switching Regulator | Linear | Due to board size, want to minimize electrical noise caused by regulator |
| 3V3 Rail Delay | Nothing / 10k ohm + 1uF + Enable Delay | 10k ohm + 1uF + Enable Delay (LDO with EN) | Resistor, Capacitor, and Delay should guarentee 3V3 starts after 1V2 has finished | 
| VPP_2V5 Filter | Diode / Nothing | Nothing | in Lattice, the diode is used to help with signal strength, however our board boots from flash so no diode is needed |

### TVS diode on +5V
- Context: the polyfuse limits current but does not stop voltage spikes.
- Options: no protection, or a TVS diode after the fuse.
- Choice: SMF5.0A from +5V to GND.
- Why: cheap protection against static and plug-in spikes on the USB connector.

## Pin Crosscheck

Reference: Lattice iCE40UP5K Pinout, revision 1.1. Compared by script.

| Pin | Name | Ref name | Verdict |
| --- | --- | --- | --- |
| 1 | VCCIO_2 | VCCIO_2 | tick |
| 2 | IOB_6a | IOB_6a | tick |
| 3 | IOB_9b | IOB_9b | tick |
| 4 | IOB_8a | IOB_8a | tick |
| 5 | VCC | VCC | tick |
| 6 | IOB_13b | IOB_13b | tick |
| 7 | CDONE | CDONE | tick |
| 8 | CRESET (barred) | creset_b | NOTE: (b) naming only, bar and _b both mean active low |
| 9 | IOB_16a | IOB_16a | tick |
| 10 | IOB_18a | IOB_18a | tick |
| 11 | IOB_20a | IOB_20a | tick |
| 12 | IOB_22a | IOB_22a | tick |
| 13 | IOB_24a | IOB_24a | tick |
| 14 | IOB_32a_SPI_SO | IOB_32a_SPI_SO | tick |
| 15 | IOB_34a_SPI_SCK | IOB_34a_SPI_SCK | tick |
| 16 | IOB_35b_SPI_SS | IOB_35b_SPI_SS | tick |
| 17 | IOB_33b_SPI_SI | IOB_33b_SPI_SI | tick |
| 18 | IOB_31b | IOB_31b | tick |
| 19 | IOB_29b | IOB_29b | tick |
| 20 | IOB_25b_G3 | IOB_25b_G3 | tick |
| 21 | IOB_23b | IOB_23b | tick |
| 22 | SPI_VCCIO1 | SPI_Vccio1 | tick |
| 23 | IOT_37a | IOT_37a | tick |
| 24 | VPP_2V5 | VPP_2V5 | tick |
| 25 | IOT_36b | IOT_36b | tick |
| 26 | IOT_39a | IOT_39a | tick |
| 27 | IOT_38b | IOT_38b | tick |
| 28 | IOT_41a | IOT_41a | tick |
| 29 | VCCPLL | VCCPLL | tick |
| 30 | VCC | VCC | tick |
| 31 | IOT_42b | IOT_42b | tick |
| 32 | IOT_43a | IOT_43a | tick |
| 33 | VCCIO_0 | VCCIO_0 | tick |
| 34 | IOT_44b | IOT_44b | tick |
| 35 | IOT_46b_G0 | IOT_46b_G0 | tick |
| 36 | IOT_48b | IOT_48b | tick |
| 37 | IOT_45a_G1 | IOT_45a_G1 | tick |
| 38 | IOT_50b | IOT_50b | tick |
| 39 | RGB0 | RGB0 | tick |
| 40 | RGB1 | RGB1 | tick |
| 41 | RGB2 | RGB2 | tick |
| 42 | IOT_51a | IOT_51a | tick |
| 43 | IOT_49a | IOT_49a | tick |
| 44 | IOB_3b_G6 | IOB_3b_G6 | tick |
| 45 | IOB_5b | IOB_5b | tick |
| 46 | IOB_0a | IOB_0a | tick |
| 47 | IOB_2a | IOB_2a | tick |
| 48 | IOB_4a | IOB_4a | tick |
| 49 | GND | GND (listed as Paddle) | NOTE: (b) naming only, same ground pad |

iCEBreaker: no differences
