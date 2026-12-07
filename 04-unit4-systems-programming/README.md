# Unit 4 — Systems programming

**Time budget:** 20 hours. **Outcome:** build a small C systems-programming
project. This is not an introductory C unit.

Keep Unit 4 work in this folder. Use `notes/` for concepts, `code/` for the
project and utilities, `tests/` for test sources and cases, `analysis/` for
compiler output, assembly, and debugging observations, and `deliverables/`
for build instructions and the final explanation.

## Learning outcomes

By the end of the unit, you should be able to:

- Reason about pointers, arrays, structs/unions, integer widths, and object
  lifetime.
- Explain stack, heap, and static storage for objects in your own program.
- Use masks, shifts, and bitwise operations while accounting for integer
  widths and signedness.
- Build and test a small C component with clear capacity, boundary, and error
  behavior.
- Relate C source to compiler output, assembly, linking, and calling
  conventions.
- Use GDB to locate and explain a bug, and describe cache locality and the
  limited role of `volatile`.

## Suggested sequence

1. **Representation and memory — about 4 hours:** inspect object widths,
   pointers, arrays, structs, lifetime, and storage duration. Use small
   programs and compiler diagnostics to check hypotheses.
2. **Bit operations — about 3 hours:** design a data format and derive masks,
   shifts, and extraction/update operations. Explicitly handle signedness and
   invalid bit positions.
3. **Project and tests — about 6 hours:** implement a circular buffer or
   related bounded data structure. Define invariants and test full, empty,
   wraparound, and boundary behavior.
4. **Toolchain and debugging — about 4 hours:** compile, link, inspect
   assembly, and use GDB to debug a fault in your own program. Explain what
   the compiler output does and does not guarantee.
5. **Review — about 3 hours:** document object lifetime, representation
   choices, test evidence, and remaining limitations.

## Work and deliverables

1. Implement a circular buffer with explicit capacity, wraparound, and
   full/empty behavior.
2. Build a bit-manipulation utility for a data format you define. Test invalid
   bit positions and signed/unsigned edge cases.
3. Inspect compiler output for small C functions and connect key instructions
   to source behavior and the applicable calling convention.
4. Use GDB to debug a deliberately introduced fault in your own test program.
5. Optional stretch: implement a fixed-buffer allocator and document
   alignment, fragmentation, and failure behavior.
6. In `deliverables/`, include source, meaningful tests, build/run
   instructions, and notes explaining memory and representation choices.

## Pasting this brief into an AI tutor

> You are my rigorous C systems-programming tutor. I already know C and
> general programming; do not spend time on beginner syntax unless a gap
> appears. Help me reason about memory, object representation, bitwise
> operations, compiler output, debugging, and tests. Do not write my project
> or produce a ready-to-submit solution.
>
> Start by asking about my compiler, platform, C standard, and current
> familiarity with pointers and memory. Teach by examining small examples and
> asking me to predict behavior. Be precise about integer widths, signedness,
> object lifetime, and implementation-defined or undefined behavior; do not
> guess compiler behavior without the relevant target and flags.
>
> Guide me through specifying a circular buffer and a bit-manipulation
> utility. Ask me to define invariants and error behavior before discussing
> implementation. Help me design tests for empty/full states, wraparound,
> capacity boundaries, invalid bit positions, and signed/unsigned edges.
> When reviewing code, point to the earliest faulty assumption and explain a
> fix conceptually before showing a small illustrative example.
>
> Help me inspect compiler output and use GDB as a learning tool. Distinguish
> what the C language guarantees from what one compiler/ABI happens to do.
> Explain that `volatile` is not a general synchronization primitive. Do not
> encourage unsafe memory tricks; focus on the stated program and standard
> behavior. Keep track of concepts mastered, questions, and the next
> independently actionable task.

## Exit check

Explain where key objects in your project live, how their lifetime is
managed, and how one bit-level operation maps to the represented value.
Demonstrate relevant edge cases with tests.
