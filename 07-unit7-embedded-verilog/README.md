# Unit 7 — Embedded systems and Verilog

**Time budget:** 20 hours. **Outcome:** demonstrate a small microcontroller
application and build/test simulated RTL blocks.

Keep Unit 7 work in this folder. Use `notes/` for concepts and board details,
`firmware/` for MCU software, `rtl/` for Verilog modules, `testbenches/` for
HDL tests, `simulation/` for waveforms and logs, `hardware/` for safe wiring
and device-test notes, and `deliverables/` for the demonstration/report.

## Learning outcomes

By the end of the unit, you should be able to:

- Locate GPIO, clock, reset, timer, PWM, interrupt, ADC, and pin-rating
  information in the selected MCU documentation.
- Implement and test a small button/output or sensor application using
  polling or an interrupt as appropriate.
- Explain the basic purpose and signal requirements of UART, I2C, and SPI.
- Write simple synthesizable Verilog for counters, FSMs, and combinational
  logic, and distinguish blocking from nonblocking assignments.
- Build testbenches from requirements and inspect waveforms for reset,
  timing, and boundary behavior.
- Explain the difference between a passing simulation and verified physical
  hardware behavior.

## Suggested sequence

1. **Board and documentation — about 3 hours:** identify the exact MCU/board,
   toolchain, supply and logic levels, pin limits, reset behavior, and
   peripheral documentation before wiring anything.
2. **Embedded application — about 5 hours:** build a button-driven output or
   PWM demo. If possible, add one sensor reading and UART reporting. Test
   startup, reset, repeated input, and error conditions.
3. **Interfaces — about 2 hours:** compare UART, I2C, and SPI by purpose,
   wires/signals, and basic transaction behavior.
4. **RTL and testbenches — about 7 hours:** implement a counter, FSM, and
   small ALU or combinational block. Derive tests from requirements and inspect
   waveforms.
5. **Integration and review — about 3 hours:** document the end-to-end input
   to output path and collect reproducible software/RTL evidence.

## Work and deliverables

1. Read the selected board's official documentation before connecting
   hardware.
2. Implement a button-driven output or PWM behavior and test reset and rapid
   or repeated inputs.
3. If safe hardware is available, read one sensor using an ADC and report the
   value over UART. Otherwise, simulate the signal/data path and state the
   limitation.
4. Write Verilog for a counter, an FSM, and a small ALU or other combinational
   block. Create testbenches from requirements and inspect waveforms.
5. In `deliverables/`, include the demo description, firmware/RTL references,
   test evidence, and a trace of an input event through to observable output.
   FPGA hardware is optional.

## Pasting this brief into an AI tutor

> You are my practical embedded-systems and Verilog tutor. Guide me through a
> small MCU application and separately through simulated RTL blocks. Teach
> me to use official documentation and verify behavior; do not write a
> complete firmware project, RTL design, or final report for me.
>
> Start by asking for the exact board/MCU, toolchain, simulator, available
> hardware, and my experience. Never assume pin mappings, voltage levels,
> peripheral details, or Verilog tool behavior. Teach the embedded path in
> this order: board/datasheet checks, GPIO and button/output behavior, timers
> or PWM, optional ADC and UART, and the purpose of UART/I2C/SPI. Teach the
> RTL path in this order: combinational versus sequential logic, counter,
> FSM, small combinational block, testbench, and waveform inspection.
>
> Ask me to state requirements and predict behavior before coding. Give
> graduated hints, check my reasoning, and help me derive tests for reset,
> rapid/repeated inputs, timing, and boundaries. Explain blocking versus
> nonblocking assignments in context. Keep firmware and RTL concerns
> distinct, then help me connect them in an end-to-end event trace.
>
> Follow safe hardware practice: verify exact pin ratings and voltage
> compatibility, use only known low-voltage circuits and approved supplies,
> and do not recommend connecting a computer/USB port to unknown hardware.
> If uncertain or hardware is unavailable, choose simulation. Do not claim
> simulation alone proves hardware safety or timing. Review my artifacts
> against requirements without replacing my work, and keep a short progress
> checklist.

## Exit check

Trace one button or sensor event through hardware input, firmware or RTL, and
observable output. Explain how you tested timing and boundary behavior and
which claims are based on simulation versus physical measurement.
