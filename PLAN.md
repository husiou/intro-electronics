# Eight-Week Computer Engineering Roadmap

An intensive **160-hour survey** of core computer engineering: digital logic,
sequential systems, architecture, systems programming, circuits, electronics,
embedded systems, HDL, and a capstone.

The longer-term target is to design a CPU and then a microcontroller system in
Verilog/RTL. The eight-week sprint is a starting point for that goal, not enough
time to master or implement a complete microcontroller. See the
[RTL-to-CPU-to-microcontroller path](09-beyond-8-weeks/).

## Starting point and expectations

This version assumes you already have:

- C programming and general CS/data-structures experience;
- math through Calculus III; and
- physics through electricity and magnetism.

If any assumption is inaccurate, use part of your weekly problem-solving time
to review that prerequisite before moving on. The schedule is ambitious:
**20 hours per week for eight weeks**. It is a foundation-building sprint, not
mastery of every subject or a replacement for a CPE degree.

**You do the work:** the weekly folders contain topics, practice prompts, lab
briefs, and deliverables, but no finished programs, worked solutions, or
capstone implementation. Write the code, do the derivations, and make the
design decisions yourself.

## Eight-week schedule

| Week | Focus | Deliverable |
| --- | --- | --- |
| [1 — Digital logic](01-week1-digital-logic/) | Number representation, Boolean logic, combinational circuits | Simulated 4-bit ALU |
| [2 — Sequential logic](02-week2-sequential-logic/) | Flip-flops, registers, counters, FSMs, timing | Tested sequential system |
| [3 — Computer architecture](03-week3-computer-architecture/) | Datapath, ISA, RISC-V assembly, memory | Documented basic CPU design and instruction traces |
| [4 — Systems programming](04-week4-systems-programming/) | C memory model, bit operations, assembly, caches, debugging | Small systems-programming project |
| [5 — Circuit analysis](05-week5-circuit-analysis/) | KCL/KVL, nodal analysis, AC, transients, RLC | Analyzed and simulated circuit report |
| [6 — Electronics](06-week6-electronics/) | Diodes, transistors, MOSFETs, op-amps | Simulated and, if equipment permits, tested circuit |
| [7 — Embedded systems and Verilog](07-week7-embedded-verilog/) | MCU peripherals, protocols, RTL, testbenches | Microcontroller demo and simulated RTL modules |
| [8 — Capstone](08-week8-capstone/) | Integrate, test, document, present | Demonstrated, measured project |
| [Beyond Week 8](09-beyond-8-weeks/) | Build RTL depth in stages | CPU core, then a microcontroller system |

## Weekly 20-hour template

Use the same time budget each week; adjust the mix if a topic needs more
hands-on time, but keep the total realistic.

| Activity | Hours/week |
| --- | ---: |
| Reading, lectures, and concept review | 5 |
| Mathematical and theoretical problem solving | 4 |
| Programming and simulation | 5 |
| Hardware labs or design work | 4 |
| Review, testing, and documentation | 2 |
| **Total** | **20** |

Do not spend the full week watching lectures. Begin each lab with a written
prediction; finish with test evidence and an explanation of what did or did
not match.

## Tools and resources

- **Digital logic / CPU:** Logisim Evolution; nand2tetris; *Computer
  Organization and Design: RISC-V Edition*.
- **Circuits / electronics:** LTspice or another SPICE simulator; *Lessons in
  Electric Circuits*; *Practical Electronics for Inventors*; *The Art of
  Electronics* as a reference.
- **Embedded:** a microcontroller you can access, its official documentation,
  a compiler/toolchain, and a serial terminal. STM32 is a useful option; an
  Arduino-class board is fine if that is what you have.
- **RTL / FPGA:** a Verilog simulator and waveform viewer. An FPGA board is
  optional for this sprint; simulation is sufficient for the Week 7 deliverable.
- **Systems:** a C compiler, assembler or RISC-V simulator, Git, and GDB.

Use datasheets and official tool documentation to verify actual limits and
behavior. References support your learning; do not copy completed project
implementations.

## Safety and lab scope

Keep all physical circuit work at safe, low voltage using batteries or an
isolated, current-limited supply. Never experiment with mains wiring, wall
outlets, CRTs, microwave ovens, or other high-voltage equipment. Disconnect
power before changing a circuit; verify polarity, current limits, and pin
ratings before powering it. Capacitors can retain charge. Ask an instructor or
qualified lab supervisor before using unfamiliar equipment, and follow their
lab rules.

If you do not have hardware, complete the lab in simulation and document that
limitation. Do not connect a computer or USB port to an unknown circuit.

## Your work

Keep your own notes, derivations, schematics, source code, simulations,
measurements, test data, and project logs in [90-my-work/](90-my-work/). A
suggested layout is:

```text
90-my-work/
  notebook/
  calculations/
  schematics/
  simulations/
  code/
  measurements/
  project-logs/
```

End each week by recording what you can explain or reproduce without notes,
where your prediction differed from the evidence, and what you need to review.
