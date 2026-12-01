# Week 8 — Capstone and integration

**Time budget:** 20 hours. **Outcome:** a scoped, tested, and documented
computer-engineering project.

## Choose one direction

- **CPU/architecture:** extend your conceptual CPU and instruction traces from
  Week 3 by connecting your Week 7 ALU, registers, and controller into a tiny
  datapath in Verilog. Keep a complete CPU as a stretch goal, not a requirement
  for this week.
- **Embedded sensor system:** interface one or more sensors, use a timer or
  interrupt, process readings, and report/display results.
- **Digital computer:** combine a small ALU, registers, control logic, and a
  limited instruction-execution demonstration in a logic simulator or HDL.

Choose the option that fits your tools and interests. A complete multi-sensor
product or full processor is not expected in 20 hours. If your main goal is
CPU/MCU RTL, choose the CPU path and continue with the
[post-sprint RTL roadmap](../09-beyond-8-weeks/).

## Suggested timebox

- 2 hours: state requirements and measurable acceptance criteria.
- 3 hours: draw a block diagram/schematic and select parts or simulation tools.
- 8 hours: build a minimum working prototype in small, testable increments.
- 4 hours: run normal, boundary, reset/startup, and failure tests.
- 3 hours: document results and prepare a short demonstration.

## Required deliverables

- Problem statement, scope, and measurable acceptance criteria.
- Block diagram and schematic or architecture diagram.
- Your source code/HDL and instructions to build or run it.
- Test plan, test evidence, and raw measurements or simulator results.
- Short report: what works, what failed, known limitations, and next step.

## Completion check

Someone else can understand the design, reproduce the setup, run the tests,
and determine from the evidence whether the stated criteria were met. Keep
everything low-voltage if building hardware.
