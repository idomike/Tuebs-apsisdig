# Tiny-CNN ASIC Implementation with Zero-Skipping (SkyWater 130nm)

Implementation of a **Tiny-CNN INT8 Constant-Weight** inference accelerator on the **SkyWater 130nm (`sky130A`)** process technology using the open-source RTL-to-GDSII **LibreLane** flow. The design applies **Input Zero-Skipping** in the Conv2D layer and **Activation Zero-Skipping** in the Fully Connected (FC) layer with a *3-stage pipelined* architecture at `CLOCK_PERIOD = 45.0 ns` (~22.2 MHz).

## Project Information
- **Designers:** Ridho Ramadani Saputra, Muhammad Adib Althoriq, Yahya Musyaffa Ahsan
- **Sign-Off Run:** `RUN_2026-12-14_20-52-36`
- **Functional Accuracy:** 20 / 20 test samples match 100% with the Python INT8 reference model.
- **Manufacturing Status:** Antenna Passed, LVS Passed (0 errors), DRC Passed (0 errors).

## Directory Structure
- `src/` : Verilog RTL source code (`tiny_cnn_top.v`) and INT8 constant weight parameters (`weights_const.vh`).
- `tb/` : Functional verification *testbench* (`tb_tiny_cnn.v`), test vectors (`test_vectors.hex`), and *waveform* output (`dump.vcd`).
- `fpga/` : *Top-level wrapper* (`fpga_top_wrapper.v`) and *timing constraints* (`constraints.xdc`) for the Artix-7 FPGA evaluation boards (Nexys A7 / Basys 3).
- `librelane/` : ASIC flow configuration (`config.json`), sign-off metrics summary (`metrics.json`), final physical outputs (`tiny_cnn_top.gds`, `tiny_cnn_top.def`, `tiny_cnn_top.nl.v`), and log directory (`reports/`).
- `docs/` : FPGA vs. ASIC implementation comparison analysis documentation (`FPGA_vs_ASIC_Analysis.md`).

## How to Re-Run
1. **RTL Simulation (`Icarus Verilog`):**
   ```bash
   cd tb
   iverilog -I ../src -o sim.vvp ../src/tiny_cnn_top.v tb_tiny_cnn.v && vvp sim.vvp
   ```
2. **Synthesis & Physical Implementation (`LibreLane`):**
   ```bash
   cd librelane
   librelane config.json
   ```
