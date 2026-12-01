# Week 3 — Computer architecture

**Time budget:** 20 hours. **Outcome:** document a basic CPU design and trace
instructions through it.

## Study

- CPU organization: registers, ALU, datapath, control unit, and status signals.
- Instruction set architecture, instruction formats, and addressing modes.
- RISC-V assembly and the fetch-decode-execute cycle.
- Memory and the hierarchy from registers through cache and RAM.
- Single-cycle datapath concepts and the relationship between instructions
  and hardware operations.

## Work yourself

1. Write small RISC-V assembly routines for arithmetic, branching, loops, and
   memory access using a simulator or supported environment.
2. Trace the register and memory changes for each instruction in your own
   examples.
3. Draw a conceptual single-cycle datapath. Show how a few instruction types
   select operands, perform work, and write results.
4. Compare a register access, cache hit, and main-memory access conceptually;
   explain why locality matters.

## Deliverable

A documented basic CPU/datapath design, a few original RISC-V programs, and
instruction traces. Keep the scope conceptual; implementing a complete CPU is
not required this week.

## Exit check

Given a simple instruction, explain which architectural state it reads,
what operation occurs, and what state changes afterward.
