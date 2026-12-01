# Week 7 — Embedded systems and Verilog

**Time budget:** 20 hours. **Outcome:** a microcontroller demo and simulated
RTL blocks.

## Study

### Embedded systems

- MCU architecture, GPIO, clocks, reset, timers, PWM, interrupts, and ADC.
- Polling versus interrupt-driven design; basic embedded C and debugging.
- UART, I2C, and SPI purposes and basic signal/interface requirements.
- Datasheet checks for pin ratings, voltage compatibility, and peripherals.

### Verilog / RTL

- Modules, ports, combinational and sequential logic.
- Blocking versus nonblocking assignments.
- Testbenches, simulation, waveform inspection, and basic synthesis concepts.

## Work yourself

1. Read your chosen board's documentation before connecting anything.
2. Implement a button-driven output or PWM behavior and test reset and
   repeated/rapid inputs.
3. If hardware is available, read one sensor using an ADC and report the
   measurement over UART. Otherwise, simulate the signal/data path.
4. Write Verilog for a counter, an FSM, and a small ALU or other combinational
   block. Create testbenches from the requirements and inspect waveforms.
5. Keep the microcontroller and HDL parts small; prioritize tests and clear
   explanations over feature count.

## Deliverable

A short embedded-system demonstration (physical or simulated) plus simulated
Verilog modules and test evidence. An FPGA board is optional.

## Exit check

Trace one sensor/button event through input hardware, firmware or RTL, and its
observable output. Explain how you tested timing and boundary behavior.
