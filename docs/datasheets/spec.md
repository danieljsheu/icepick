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
