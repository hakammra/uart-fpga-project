# UART Transceiver on DE0-Nano

A group project for **EN2111 Electronic Circuit Design** at the University of Moratuwa. We built a UART transmitter and receiver in Verilog, verified their operation with a ModelSim testbench, and demonstrated serial communication on DE0-Nano FPGA hardware.

## What it does

- Uses a 50 MHz FPGA clock to send and receive 8-bit UART frames at 9,600 baud (one start bit, eight data bits, and one stop bit).
- Takes a hexadecimal digit from four switches and sends it when the button is pressed.
- Shows the received value on LEDs and external seven-segment displays. The receiver checks the start and stop bits and synchronizes the incoming serial signal.

## Verification

The [`uart_tb` testbench](testbench/uart_tb.v) connects the transmitter output to the receiver input and checks all hexadecimal values from `0` to `F`. It uses a shorter bit period to make simulation faster. [Watch the ModelSim simulation recording](videos/uart_sim_all.mp4).

The hardware demonstration used DE0-Nano boards and external seven-segment displays. We also observed the transmitted UART signal on an oscilloscope.

| Hardware setup | UART signal on the oscilloscope |
| :---: | :---: |
| <img src="assets/hardware-setup.jpg" alt="DE0-Nano UART hardware demonstration with external displays" width="320"> | <img src="assets/uart-oscilloscope.jpg" alt="UART serial waveform measured on an oscilloscope" width="480"> |

## Project files

- [`rtl/`](rtl/) — transmitter, receiver, core, and DE0-Nano top module.
- [`display/`](display/) — hexadecimal to seven-segment decoder.
- [`testbench/`](testbench/) — UART loopback testbench (`uart_tb` is the simulation top).
- [`videos/`](videos/) — simulation recording.

The FPGA implementation top is `nano_uart_top`. Simulation can run without an FPGA board.

**Group 14:** L.U.A. Gunasekara, U.A. Gunathunga, and M.R.A. Hakam.
