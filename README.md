# klein-star-ein

An Artix-7 board: XC7A100T-2FGG484 with 16-bit DDR3L (two x8 chips), USB-C power in, and an RP2040 as USB-JTAG and UART bridge. A KiCad 10 project, 10 copper layers, 60 x 54 mm. Layout is still in progress.

![The board](https://github.com/zbigos/klein-star-ein/blob/renders/angled.png?raw=true)

## Opening it

1. Clone [gigalib](https://github.com/zbigos/kicad-gigalib) and set `GIGALIB_DIR` to your copy under **Preferences → Configure Paths**.
2. Open `hw/klein-star-ein.kicad_pro`.

The library tables are in the project, so there are no libraries to add by hand.

## Sheets

| File | What is on it |
|---|---|
| `klein-star-ein` | top sheet, power flags, mounting holes |
| `ch0_bank34`, `ch0_bank35` | DDR3L: address and command, data and both memory chips |
| `ddr3_term` | fly-by termination, VTT and VREF |
| `bank13` to `bank16`, `gtp_216` | the other FPGA banks. PMOD1 and PMOD2 are on `bank13`, PMOD3 on `bank15`, PMOD4 on `bank16` |
| `config` | configuration flash, JTAG, PROGRAM_B |
| `power` | FPGA supply pins and decoupling |
| `power_supply` | the four bucks and their sequencing |
| `usb_bridge` | USB-C, RP2040 and its flash |
| `leds` | eight LEDs with MOSFETs |

## Parts that are not in gigalib

All capacitors, resistors and inductors, the DDR3L chips (U2, U3) and their VTT regulator (U5), the flash chips of the FPGA and the RP2040 (U14, U7, the same W25Q128JV), the FPGA's clocks (X1, X3) and the RP2040's (X2), the LEDs (D1 to D8), their MOSFETs (Q1 to Q4) and the ESD and TVS diodes (D9 to D20) come from gigalib. These don't:

| Ref | Part | Symbol | Footprint |
|---|---|---|---|
| U1 | XC7A100T-2FGG484I | project | KiCad |
| U6 | RP2040 | project | KiCad |
| U8 | USBLC6-2SC6 | project | KiCad |
| U9 | MAX20408AFOE/VY+ | project | project |
| U10 to U13 | AP61300Z6-7 | project | KiCad |
| RN1 to RN7 | YC124-JR-0739RL | project | KiCad |
| J3 | SWD header, 1x3, 2.54 mm | project | KiCad |
| J6 | JTAG header, 2x7, 2.54 mm | KiCad | KiCad |
| J2 | USB4105-GF-A | project | KiCad |
| J4, J5, J7, J8 | PMOD sockets, 2x6, 2.54 mm | KiCad | KiCad |
| SW2 to SW4 | PTS810 buttons | project | KiCad |
| H1 to H4 | M3 mounting holes | KiCad | KiCad |

"project" is `hw/klein-star-ein.kicad_sym` and `hw/klein-star-ein.pretty`.

## Pinout

![Ball map](fpga/ballmap.png)

Planned with [xilinx-ballout-tools](https://github.com/zbigos/xilinx-ballout-tools). Change `fpga/klein-star-ein.yaml`, then run the tool to get the other files again:

```sh
ballout plan klein-star-ein.yaml -o out
```

| File | Contents |
|---|---|
| `fpga/klein-star-ein.yaml` | the configuration: interfaces and locked balls |
| `fpga/pins.xdc` | constraints for Vivado |
| `fpga/pinout.csv` | every signal with its ball, bank and I/O standard |

## Clocks

| | X1 | X3 |
|---|---|---|
| For | your logic | the DDR3 controller (MIG system clock) |
| Balls | W19 (P), W20 (N), bank 14 | H3 (P), G3 (N), bank 35 |
| Ports | `clk100_p`, `clk100_n` | `ddr3_sys_clk_p`, `ddr3_sys_clk_n` |
| Coupling | direct, R4 (100R) at the balls | AC, biased to 0.675 V, R77 (100R) at the balls |

Both are 100 MHz LVDS oscillators. AMD wants the controller's system clock in the same I/O column as the memory banks (UG586), so X1 can't be used for it. X3 is AC coupled because bank 35 runs at 1.35 V, and LVDS can go above what its inputs allow.

In the constraints:

```tcl
set_property -dict {PACKAGE_PIN W19 IOSTANDARD LVDS_25 DIFF_TERM FALSE} [get_ports clk100_p]
set_property -dict {PACKAGE_PIN W20 IOSTANDARD LVDS_25 DIFF_TERM FALSE} [get_ports clk100_n]
create_clock -name clk100 -period 10.000 [get_ports clk100_p]

set_property -dict {PACKAGE_PIN H3 IOSTANDARD DIFF_SSTL135} [get_ports ddr3_sys_clk_p]
set_property -dict {PACKAGE_PIN G3 IOSTANDARD DIFF_SSTL135} [get_ports ddr3_sys_clk_n]
create_clock -name ddr3_sys_clk -period 10.000 [get_ports ddr3_sys_clk_p]
```

## Render

Every push draws the board from above, below and at an angle. The pictures are attached to the run under Actions. Those of `master` also go to the branch [`renders`](https://github.com/zbigos/klein-star-ein/tree/renders).

### Blender

![The board in Blender](docs/blender/angle.jpg)

Made by hand with [kicad-blender-render](https://github.com/zbigos/kicad-blender-render) on 2026-12-25, also from [above](docs/blender/top.jpg) and [below](docs/blender/bottom.jpg). Parts not placed on the board yet are left out.
