
# Verilog FPGA Peripherals & BIST

Verilog RTL designs and testbenches for common digital peripherals and hardware self-testing, developed and simulated using Xilinx Vivado.

## Included Modules

- **UART** — Asynchronous serial transmitter/receiver logic, baud rate tick generation, and testbench verification.
- **SPI** — Serial Peripheral Interface master/controller data shifting and clock/chip-select control.
- **PWM** — Pulse-Width Modulation generator with configurable duty cycle and period resolution.
- **I2C** — Two-wire serial bus control (`SCL`/`SDA`) for register/byte transfers and bus timing.
- **LCD** — Character LCD control/initialization and data/command sequencing.
- **Switch & LED BIST** — Built-In Self-Test logic for verifying switch inputs and LED outputs.
