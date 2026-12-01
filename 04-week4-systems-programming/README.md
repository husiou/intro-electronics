# Week 4 — Systems programming

**Time budget:** 20 hours. **Outcome:** a small C systems-programming project.
This is not an introductory C week.

## Study

- Pointers, pointer arithmetic, arrays, structs/unions, and integer widths.
- Stack, heap, static storage, object layout, and lifetime.
- Bitwise operations, masks, shifts, and representation of signed values.
- Compilation, linking, debugging with GDB, and reading compiler output.
- C/assembly relationship, calling conventions, and basic assembly inspection.
- Cache locality, memory-mapped I/O, `volatile`, and interrupt/shared-state
  considerations. Treat `volatile` as a limited tool, not a synchronization
  primitive.

## Work yourself

1. Write a circular buffer with explicit capacity, wraparound, and
   full/empty behavior; test boundary cases.
2. Build a bit-manipulation library around a data format you define. Test
   invalid bit positions and signed/unsigned edge cases.
3. Inspect compiler output for a few small C functions and connect it to the
   source and calling convention.
4. Use GDB to debug a deliberately introduced fault in your own test program.
5. Optional stretch: create a small allocator for a fixed buffer; document
   alignment, fragmentation, and failure behavior.

## Deliverable

A small, tested C systems project with build instructions, meaningful tests,
and notes explaining its memory and representation choices. Write the code
yourself.

## Exit check

Explain where key objects live, how their lifetime is managed, and how a
specific bit-level operation maps to the underlying representation.
