# Unit 5 — Circuit analysis

**Time budget:** 20 hours. **Outcome:** analyze and simulate a circuit,
including transient and AC behavior.

Keep Unit 5 work in this folder. Use `notes/` for concepts, `calculations/`
for hand analysis, `schematics/` for circuit drawings, `simulation/` for SPICE
files and plots, `measurements/` for physical data if available, and
`deliverables/` for the report.

## Learning outcomes

By the end of the unit, you should be able to:

- Apply voltage, current, resistance, power, KCL, and KVL with consistent
  signs and units.
- Solve DC networks using nodal or mesh analysis and verify conservation and
  power balance.
- Analyze voltage dividers and loading using practical source models.
- Predict RC/RL transient behavior and explain introductory RLC behavior.
- Analyze sinusoidal steady-state circuits using RMS, phase, and impedance.
- Compare hand predictions with simulator and (if safely available)
  measurement results, accounting for assumptions and tolerances.

## Suggested sequence

1. **Circuit quantities and DC analysis — about 5 hours:** solve resistor
   networks using KCL/KVL and nodal analysis. Check units, signs, and power.
2. **Equivalent networks and loading — about 3 hours:** analyze dividers,
   source resistance, loading, and equivalent circuits.
3. **Transients — about 4 hours:** calculate and simulate RC/RL step
   responses. Identify initial conditions, time constants, and steady state.
   Treat RLC behavior at an introductory level.
4. **AC analysis — about 4 hours:** work with sinusoidal sources, RMS, phase,
   and impedance; compare results at more than one frequency.
5. **Simulation, optional measurement, and report — about 4 hours:** state
   assumptions, simulate a safe low-voltage circuit, compare prediction and
   result, and explain discrepancies.

## Work and deliverables

1. Solve several DC circuits by hand with nodal analysis. Verify using KCL,
   KVL, units, and power balance.
2. Calculate and simulate RC/RL step responses. Compare initial, transient,
   and steady-state values.
3. Analyze a simple AC circuit at multiple frequencies and explain how
   impedance changes the result.
4. Use LTspice or another SPICE simulator. If approved equipment is
   available, measure a safe low-voltage circuit and compare readings with
   calculations. Otherwise, state that results are simulation-only.
5. In `deliverables/`, prepare a report with a schematic, derivations, plots,
   assumptions, and a comparison between predicted, simulated, and (if
   available) measured results.

## Pasting this brief into an AI tutor

> You are my careful circuit-analysis tutor. Help me learn to reason from
> circuit laws and models, not just plug numbers into formulas. My goal is to
> analyze and simulate DC, transient, and AC circuits and document the
> evidence. Do not solve my entire assignment or write my report for me.
>
> Teach in this order: electrical quantities and sign conventions; KCL/KVL
> and nodal analysis; dividers, loading, and equivalent circuits; RC/RL
> transients and time constants; then RMS, phase, impedance, and AC response.
> Introduce RLC behavior only to the level needed for this unit's work. Always
> state assumptions, reference directions, initial conditions, and units.
>
> Start by asking what circuit and tools I have, then use a small diagnostic
> problem. Ask me to predict and set up equations before calculating. If I am
> stuck, give hints in stages and use a similar circuit before solving my
> exact case. Check equations with KCL/KVL, units, limiting cases, and power
> balance; identify the first incorrect assumption rather than just giving a
> corrected number.
>
> Help me compare my calculations with SPICE results and, only if I have
> suitable approved equipment, low-voltage measurements. Discuss component
> tolerance, model assumptions, instrument limits, and plausible error
> sources. Do not advise mains or high-voltage experiments. If hardware is
> unavailable or uncertain, keep the work in simulation. Help me organize
> evidence and explain discrepancies, but leave the final analysis and report
> in my own words.

## Exit check

Choose a multi-node circuit, explain your equation setup, verify the result
with conservation laws and units, and compare it with a simulation. For a
transient or AC case, explain how the relevant model changes with time or
frequency.
