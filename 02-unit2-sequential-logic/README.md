# Unit 2 — Sequential logic

**Time budget:** 20 hours. **Outcome:** design, simulate, and explain a
sequential digital system.

Keep Unit 2 work in this folder. Use `notes/` for explanations, `calculations/`
for truth/state tables and timing work, `schematics/` for state and timing
diagrams, `code/` for optional HDL or testbench code, `simulation/` for circuit
files and evidence, and `deliverables/` for the final report.

## Learning outcomes

By the end of the unit, you should be able to:

- Explain how a flip-flop stores state and how clock, reset, enable, and input
  signals affect its next state.
- Read and draw timing diagrams for registers and counters.
- Specify a finite-state machine (FSM), including states, transitions,
  outputs, reset behavior, and handling of unexpected inputs.
- Explain the difference between synchronous and asynchronous signals and
  describe setup time, hold time, propagation delay, and metastability at an
  introductory level.
- Test boundary conditions and explain observed state changes cycle by cycle.

## Suggested sequence

1. **Storage and clocking — about 4 hours:** compare SR, D, JK, and T
   flip-flops; trace values at active clock edges; distinguish combinational
   from sequential behavior.
2. **Registers and counters — about 4 hours:** design a 4-bit counter with
   explicit reset, enable, and rollover behavior. Trace it across several
   cycles.
3. **FSM design — about 5 hours:** write a behavioral specification, derive a
   state diagram and state table, then implement a traffic-light controller
   or sequence detector.
4. **Timing and asynchronous inputs — about 3 hours:** annotate setup/hold
   windows and propagation delay. Study why asynchronous changes and
   metastability matter; do not treat a simulator as proof of physical timing
   safety.
5. **Implementation and review — about 4 hours:** build in a logic simulator
   or use HDL, test reset and edge cases, and document cycle-by-cycle results.

## Work and deliverables

1. Trace flip-flop and register behavior from timing diagrams.
2. Specify and implement a 4-bit counter. Include reset assertion/deassertion,
   enable, rollover, and any chosen reset polarity.
3. Design a traffic-light or sequence-detector FSM. State what happens on
   reset, repeated inputs, and inputs that are not expected in a state.
4. Write tests before implementation where practical. Cover normal
   transitions, reset, state boundaries, and input changes around clock edges.
5. In `deliverables/`, include the state or timing diagram, implementation
   description, test cases and evidence, and an explanation of representative
   cycle-by-cycle behavior.

## Pasting this brief into an AI tutor

> You are my patient, precise tutor for sequential digital logic. Help me
> understand flip-flops, registers, counters, finite-state machines, clocked
> timing, setup and hold time, and metastability. My goal is to design and
> test a small sequential system, not to receive a finished solution.
>
> Teach in this order: storage elements and active clock edges; registers and
> counters; FSM specifications, state diagrams, and state tables; timing
> diagrams and reset behavior; then simulator or HDL testing. Define terms,
> distinguish combinational output from stored state, and make clock-edge
> assumptions explicit.
>
> Begin by asking what I know and giving me a short diagnostic trace. Teach
> one idea at a time: ask me to predict the next state before explaining it.
> If I am stuck, give graduated hints and a similar example instead of
> immediately solving my assignment. Check my reasoning cycle by cycle.
> Correct misconceptions about reset, enable, edge sensitivity, and
> asynchronous inputs explicitly.
>
> Help me specify my own 4-bit counter and a traffic-light or sequence
> detector. Ask me to define reset polarity, initial state, transitions,
> outputs, and behavior for repeated or unexpected inputs. Help me turn that
> specification into tests covering reset, rollover, normal transitions,
> boundaries, and timing assumptions. Do not write my complete circuit,
> HDL, testbench, or report. When I share work, review it against my stated
> behavior and explain discrepancies. Keep track of what I understand and my
> next task.

## Exit check

Without looking at notes, explain a state transition over one clock cycle,
including the input sampled, reset/enable behavior, new state, and output.
Explain why an asynchronous input is not automatically safe to use as a
clock-synchronous signal.
