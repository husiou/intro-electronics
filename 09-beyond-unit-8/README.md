# Beyond Unit 8 — From Verilog to a CPU and microcontroller

This is the long-term continuation of the eight-unit sprint. It assumes you
have practiced basic combinational/sequential RTL and can write small
testbenches. Work at your own pace; the time ranges are estimates, not
deadlines. You will write all RTL, testbenches, and design notes yourself.
Keep notes, source code, testbenches, and project deliverables for this
long-term roadmap in this folder (subfolders are fine).

Organize work by stage: `stage-a-rtl/`, `stage-b-cpu/`,
`stage-c-microcontroller/`, and `stage-d-fpga/`. Keep each stage's notes,
designs, RTL, testbenches, results, and documentation together in its folder.
The stage folders are independent workspaces for your artifacts, not
prewritten implementations.

## What “build a microcontroller” means

A microcontroller is more than a CPU. A small one combines a CPU core with
instruction/data memory, a bus or interconnect, and peripherals such as GPIO,
timers, and UART. You can design and test such a system as RTL and run it on an
FPGA. That is different from fabricating a custom silicon chip, which requires
additional physical-design, manufacturing, and verification infrastructure.

This roadmap targets a **small educational soft microcontroller**, not a
commercial-grade chip.

## Stage A — RTL design and verification depth

**Suggested effort:** 4–8 weeks.

### Learn

- Synthesizable Verilog style, module boundaries, parameters, and clean
  combinational/sequential separation.
- Clocked logic, reset strategy, counters, FSMs, and registered interfaces.
- Self-checking testbenches, assertions or equivalent checks, corner cases,
  and waveform debugging.
- Synthesis versus simulation, inferred hardware, latches, timing constraints,
  and basic static timing reports.
- FPGA development flow: constraints, synthesis, place-and-route, programming,
  and board-level debugging, if you have an FPGA board.

### Build yourself

Implement and thoroughly test reusable blocks: an ALU, register file,
counter/timer, GPIO register block, and a UART transmitter/receiver. Test reset,
invalid inputs, boundary values, and back-to-back transactions. Keep a list of
specification-to-test mappings.

### Exit check

You can explain what hardware your RTL infers, show tests for its edge cases,
and distinguish a passing simulation from a design that is timing-clean after
synthesis.

## Stage B — Design a small CPU core

**Suggested effort:** 6–12 weeks.

### Learn

- Choose or define a small, documented instruction set; start with a compact
  subset rather than implementing a full commercial ISA.
- Instruction fetch, decode, execute, memory access, and writeback.
- Program counter, register file, ALU, control logic, branches, and load/store.
- Single-cycle implementation first; then consider a multi-cycle or pipelined
  design only after the simple core is verified.
- Instruction and data memory models, reset/initialization, and program images.

### Build yourself

1. Write the ISA specification and instruction encodings before coding.
2. Draw the datapath and control signals; define module interfaces.
3. Implement and test each block independently.
4. Integrate a single-cycle core and verify short programs with a
   cycle-by-cycle reference model or hand-checked traces.
5. Test arithmetic boundaries, branches taken/not taken, memory addresses,
   reset, and unsupported instructions.
6. If time permits, load the core on an FPGA and demonstrate a tiny program.

### Exit check

You can run a short program from instruction memory, explain each state change,
and show automated tests that check both expected results and important failure
cases.

## Stage C — Turn the CPU into a microcontroller system

**Suggested effort:** 8–16 weeks.

### Learn

- Memory map and bus transactions; address decoding and wait/ready behavior.
- ROM/RAM interfaces and how software accesses peripherals.
- GPIO, timer/counter, UART, and interrupts.
- Interrupt request, prioritization at a basic level, saving/restoring CPU
  state, and return-from-interrupt behavior.
- Reset/boot flow, simple firmware image loading, and hardware/software
  integration.
- Clock-domain crossing fundamentals when peripherals use different clocks.

### Build yourself

1. Connect the CPU to instruction and data memory.
2. Specify a simple bus and memory map, then create a bus testbench.
3. Add one peripheral at a time: GPIO, timer, then UART.
4. Add a basic interrupt path only after polling-based peripheral access works.
5. Write tiny test programs that access memory-mapped peripherals; you write
   both firmware and RTL.
6. Verify full-system behavior in simulation before attempting board
   integration.

### Exit check

Your system boots a small program, reads or writes a peripheral through its
memory map, and has test evidence for reset, normal transactions, and at least
one error or boundary case.

## Stage D — FPGA integration and next steps

**Suggested effort:** ongoing.

- Use a supported FPGA board and its official pin, clock, and I/O constraints.
- Synthesize, inspect timing reports, and fix timing or resource problems
  rather than assuming simulation guarantees hardware operation.
- Validate the CPU and each peripheral independently before full integration.
- Keep a hardware/software interface specification and regression test suite.
- Compare your educational design with an open-source CPU or MCU RTL project
  only after you have a working version of your own. Use comparisons to learn,
  not to substitute for your design process.

## Suggested project milestones

1. Combinational ALU with self-checking tests.
2. Register file, program counter, and instruction decoder.
3. Minimal single-cycle CPU running a tiny test program.
4. Memory-mapped GPIO and timer.
5. UART and a simple interrupt path.
6. FPGA demonstration with a documented test report.

Do not skip verification to add features. For each milestone, state the
behavior, write tests from the specification, then implement the design.

## Pasting this brief into an AI tutor

> You are my long-term RTL, CPU, and microcontroller tutor. Guide me through
> the stages in this roadmap: robust RTL and verification, a small CPU core,
> a memory-mapped microcontroller system, and optional FPGA integration. I
> want to design and verify the system myself; do not generate a complete
> CPU or microcontroller implementation for me.
>
> Start by asking about my RTL experience, simulator, toolchain, FPGA board
> (if any), and current project stage. Help me choose a small educational
> specification before implementation. Teach one concept at a time, ask me
> to predict behavior, and use graduated hints. For each block, help me
> identify interfaces, reset/clock assumptions, invariants, and corner cases.
> Encourage self-checking tests tied to the specification and inspect
> waveforms to explain failures.
>
> Keep the stages incremental: verify reusable blocks before integration;
> define an ISA and datapath before coding a CPU; verify instruction traces
> before adding peripherals; use polling before adding interrupts; and
> simulate a complete system before attempting FPGA deployment. Ask me to
> document test-to-requirement coverage and distinguish simulation,
> synthesis/timing evidence, and board-level evidence. Never imply that a
> passing simulation guarantees timing-clean or safe hardware.
>
> Do not assume an ISA, bus protocol, FPGA family, pinout, clock constraint,
> or tool syntax. Ask for the exact target and documentation. For hardware,
> follow the board's official constraints and low-voltage safety practices.
> Review my own work against its specification, identify the earliest
> incorrect assumption, and help me decide the next bounded task. Keep
> project artifacts organized by stage in this folder.
