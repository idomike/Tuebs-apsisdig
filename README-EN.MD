# Tiny-CNN ASIC Implementation with Zero-Skipping (SkyWater 130nm)

Implementation of the **Tiny-CNN INT8 Constant-Weight** inference accelerator on the **SkyWater 130nm (`sky130A`)** process technology using the open-source RTL-to-GDSII workflow **LibreLane**. The design implements **Zero-Skipping Input** in the Conv2D layer and **Zero-Skipping Activation** in the Fully Connected (FC) layer with a *3-stage pipelined* architecture at `CLOCK_PERIOD = 45.0 ns` (~22.2 MHz).

## Project Information
- **Designers:** Ridho Ramadani Saputra, Muhammad Adib Althoriq, Yahya Musyaffa Ahsan
- **Sign-Off Run:** `RUN_2026-12-14_20-52-36`
- **Functional Accuracy:** 20 out of 20 test samples matched the Python INT8 reference model 100%.
- **Manufacturing Status:** Antenna Passed, LVS Passed (0 errors), DRC Passed (0 errors).

## Directory Structure
- `src/` : Verilog RTL source code (`tiny_cnn_top.v`) and INT8 constant weight parameters (`weights_const.vh`).
- `tb/` : Functional verification *testbench* (`tb_tiny_cnn.v`), test vectors (`test_vectors.hex`), and *waveform* output (`dump.vcd`).
- `fpga/`: *Top-level wrapper* (`fpga_top_wrapper.v`) and *timing constraints* (`constraints.xdc`) for the Artix-7 FPGA evaluation board (Nexys A7 / Basys 3).
- `librelane/`: ASIC flow configuration (`config.json`), sign-off metrics summary (`metrics.json`), final physical output (`tiny_cnn_top.gds`, `tiny_cnn_top.def`, `tiny_cnn_top.nl.v`), and the log directory (`reports/`).
- `docs/` : Documentation on the comparative analysis of FPGA vs. ASIC implementations (

Translated with DeepL.com (free version)
