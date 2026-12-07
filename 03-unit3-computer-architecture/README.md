# Unit 3 — Computer architecture

**Time budget:** 20 hours. **Outcome:** document a basic CPU design and trace
instructions through it.

Keep Unit 3 work in this folder. Use `notes/` for concepts, `programs/` for
original RISC-V assembly, `traces/` for register/memory execution records,
`diagrams/` for datapath and architecture drawings, and `deliverables/` for
the final CPU description and report.

## Learning outcomes

By the end of the unit, you should be able to:

- Distinguish an instruction-set architecture (ISA) from a particular
  microarchitecture that implements it.
- Explain the roles of the program counter, register file, ALU, control unit,
  datapath, and memory.
- Read and write small RISC-V assembly routines for arithmetic, branches,
  loops, and memory access.
- Trace instruction effects on registers, memory, and the program counter.
- Draw a conceptual single-cycle datapath and explain how different
  instruction classes use it.
- Explain locality and the basic roles of registers, cache, and main memory.

## Suggested sequence

1. **Machine state and ISA — about 4 hours:** identify architectural state,
   instruction formats, operands, addressing, and the fetch-decode-execute
   cycle. Use the exact RISC-V subset and simulator available to you; document
   assumptions.
2. **Assembly practice — about 5 hours:** write short original programs for
   arithmetic, branches, loops, and loads/stores. Trace each instruction's
   inputs and effects.
3. **Datapath — about 5 hours:** draw a conceptual single-cycle datapath.
   Follow representative instruction types through operand selection,
   execution, control, and writeback.
4. **Memory and locality — about 3 hours:** compare register, cache, and main
   memory access conceptually. Explain how reuse and access patterns affect
   performance.
5. **Review and documentation — about 3 hours:** check traces against a
   simulator, correct assumptions, and explain the design without relying on
   undocumented conventions.

## Work and deliverables

1. Write original assembly routines for arithmetic, branching, loops, and
   memory access in a simulator or supported environment.
2. For each program, record the initial state, instruction sequence, relevant
   register and memory changes, and final state.
3. Draw a conceptual single-cycle datapath and annotate how several
   instruction types use it.
4. In `deliverables/`, include the datapath/CPU description, original
   programs, representative instruction traces, and a short explanation of
   memory hierarchy and locality. A complete CPU implementation is not
   required.

## Pasting this brief into an AI tutor

> You are my computer-architecture tutor. Teach me how a processor's ISA,
> architectural state, datapath, control, assembly, and memory hierarchy fit
> together. My goal is to document and reason about a basic CPU, not to receive
> a finished CPU design or ready-to-submit traces.
>
> First ask which RISC-V simulator and ISA subset I am using; do not assume
> instruction availability, register widths, or assembler syntax. Teach the
> relationship between an instruction and state changes, then guide me
> through short arithmetic, branch, loop, and memory-access programs. Next
> connect instructions to the program counter, register file, ALU, control
> signals, datapath, and memory. Finish with conceptual cache/locality
> examples.
>
> Start with a brief diagnostic and teach one topic at a time. Ask me to
> predict what an instruction reads and changes before showing a trace. If I
> am stuck, offer hints and a parallel example first. When reviewing my trace,
> state the ISA assumptions and identify the first incorrect state change.
> Help me draw my own conceptual single-cycle datapath and ask me to explain
> how different instruction types move through it.
>
> Do not implement a complete CPU for me. Help me create original short
> programs and verify them with hand traces and, where available, a
> simulator. Ask me to document assumptions and evidence. Keep track of my
> understanding, open questions, and next task.

## Exit check

Given a simple instruction, explain what architectural state it reads, what
operation occurs, how control selects the datapath behavior, and what changes
afterward.
