# Synchronous FIFO Design Using Verilog HDL

## Overview

Design, simulation and FPGA implementation of an 8×4 synchronous FIFO (8 locations, 4-bit data) using Verilog HDL. Data is read in the same order it is written, using a single clock domain.

## Features

- 8×4 FIFO memory organization
- Write and read pointer management
- Full and Empty flag generation
- Overflow and underflow protection
- Simultaneous read/write support
- Clock divider for hardware observation
- 4-bit output shown in binary on a multiplexed seven-segment display

## Tools and Hardware

- Verilog HDL
- Xilinx Vivado
- EDGE Artix-7 FPGA board

## RTL Schematic

![RTL Schematic](FIFO_schematic.png)

## Simulation Results

![Simulation Waveform](FIFO_vivado_sim.png)

### Verification Scenarios

- FIFO fill and empty
- Overflow and underflow protection
- Simultaneous read and write

## FPGA Implementation

The design was implemented and tested on the EDGE Artix-7 FPGA board.

## Future Enhancements

- Parameterized width and depth
- Asynchronous FIFO
- Almost Full and Almost Empty flags

## Author

**Priya Nageswari Karanam**
ECE Undergraduate | RTL Design & Verification Enthusiast
