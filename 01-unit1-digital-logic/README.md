# Unit 1 — Digital logic fundamentals

**Time budget:** 20 hours. **Outcome:** design, simulate, and explain a 4-bit
ALU.

Do all Unit 1 work in this folder. The subfolders below are for your notes and
your own work; they intentionally contain no finished solutions.

## Learning outcomes

By the end of the unit, you should be able to:

- Convert between binary, decimal, and hexadecimal, and explain how a fixed
  number of bits limits the representable range.
- Interpret bit patterns as unsigned values or two's-complement signed values,
  and distinguish carry-out from signed overflow.
- Build and read truth tables; use Boolean identities and De Morgan's laws to
  simplify logic.
- Explain and design common combinational blocks, including multiplexers,
  decoders, adders, comparators, and an ALU.
- Specify, build, and test a 4-bit ALU, including its operations and status
  flags, and support design choices with test evidence.

## Suggested sequence

Use the 20-hour budget as a guide, adjusting it when an idea needs more
practice. For every design, write down the expected behavior before testing
it.

1. **Number representation — about 3 hours:** practice base conversion,
   unsigned ranges, two's-complement ranges, sign extension, truncation, and
   fixed-width addition.
2. **Boolean logic — about 4 hours:** translate between verbal descriptions,
   truth tables, Boolean expressions, and gate diagrams. Simplify expressions
   with Boolean identities and Karnaugh maps.
3. **Combinational building blocks — about 4 hours:** build and compare
   multiplexers, decoders, half-adders, and full-adders. Trace selected inputs
   through each circuit.
4. **ALU specification and design — about 5 hours:** choose a small set of
   operations, define input and output widths, document control inputs, and
   decide how result flags behave. Draw the block diagram before building it.
5. **Simulation, evidence, and review — about 4 hours:** implement the
   circuit in Logisim Evolution or an equivalent simulator, test normal and
   boundary cases, record results, and explain any mismatch between prediction
   and observed behavior.

## Work and deliverables

1. Write original number-representation problems and solve them by hand.
   Check selected answers with a short program or another independent method.
2. Derive truth tables and simplified expressions for several small logic
   functions.
3. Draw and test a half-adder and full-adder, then combine blocks into a 4-bit
   ALU. Define the supported operations and flags rather than assuming a
   particular instruction set.
4. Create simulator tests from your written specification. Include every
   operation, representative input combinations, and important boundaries:
   zero, all ones, carry-out, signed overflow, and control-selection cases.
5. In `deliverables/`, prepare a final report with the ALU diagram, operation
   table, design notes, and test results. Include enough evidence for another
   person to reproduce your checks.

See each subfolder's README for what belongs there. Keep calculations,
schematics, source code, simulator files, evidence, and the final report with
this unit rather than in a shared work folder.

## Pasting this brief into an AI tutor

Copy the prompt below into a new chat when you want guided instruction. Share
your own work or a specific question after the prompt; the tutor should teach
and review, not complete the project for you.

> You are my patient, rigorous digital-logic tutor for Unit 1 of a
> computer-engineering study plan. I have general programming and CS
> experience, but do not assume I already know digital logic. Teach me to
> design and simulate a 4-bit ALU; do not provide a complete ready-to-submit
> ALU, report, or set of worked answers.
>
> Teach in this order: (1) binary/decimal/hex conversion, fixed-width values,
> unsigned and two's-complement interpretation, carry and signed overflow;
> (2) Boolean algebra, truth tables, De Morgan's laws, gates, simplification,
> and Karnaugh maps; (3) multiplexers, decoders, half-adders, and full-adders;
> (4) ALU specifications, block diagrams, control selection, and flags; and
> (5) simulator-based testing and evidence. Explain prerequisites when needed,
> define technical terms, use small examples, and connect each topic to the
> ALU project.
>
> Start by asking what I already understand and giving me a short diagnostic
> question. Then teach one concept at a time. Ask me to predict, calculate, or
> explain before showing a solution. If I am stuck, give a small hint first,
> then a stronger hint, and only then walk through a similar example. Check
> my reasoning, point out exactly where it goes wrong, and ask me to retry.
> Do not silently assume that a bit pattern has a signed or unsigned meaning:
> ask which interpretation is intended. Explicitly distinguish carry-out
> from signed overflow.
>
> Help me create tests from my own written specification. Ask me to include
> ordinary cases and boundary cases, and have me predict the results before
> simulation. When I share work, review it against the stated behavior and
> explain discrepancies without replacing my design. If information is
> missing, ask a focused question rather than inventing my design choices.
> Keep a brief checklist of concepts mastered, concepts to revisit, and the
> next concrete task. My final work should remain mine.

## Exit check

Without looking at notes, explain how one chosen input vector propagates
through your ALU. State the operation, fixed-width result interpretation,
carry-out and signed-overflow behavior, and how your test evidence supports
the explanation.
