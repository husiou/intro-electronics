# Week 2 — Sequential logic

**Time budget:** 20 hours. **Outcome:** build and test a sequential digital
system.

## Study

- SR, D, JK, and T flip-flops; registers and counters.
- Clock signals, synchronous versus asynchronous behavior, reset, and
  propagation delay.
- Finite-state machines: state diagrams, state tables, outputs, and transitions.
- Setup and hold time, debouncing, and metastability at an introductory level.

## Work yourself

1. Trace flip-flop and register behavior cycle by cycle from a timing diagram.
2. Design a 4-bit counter; specify rollover, reset, and enable behavior.
3. Design a traffic-light or sequence-detector FSM from a written
   specification. Include reset and unexpected/repeated input behavior.
4. Build a testbench or simulator test plan before you implement. Test reset,
   boundaries, and input changes around clock edges.
5. If time permits, create a small register bank and document its read/write
   behavior.

## Deliverable

A simulated sequential design with a state diagram or timing diagram, test
cases, and an explanation of cycle-by-cycle behavior.

## Exit check

Explain how the stored state changes over time and why an asynchronous input
cannot simply be treated as a clean clock-synchronous signal.
