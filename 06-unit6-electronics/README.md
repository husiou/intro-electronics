# Unit 6 — Electronics

**Time budget:** 20 hours. **Outcome:** design and simulate a practical
low-voltage electronics circuit.

Keep Unit 6 work in this folder. Use `notes/` for concepts, `components/` for
datasheet findings and part choices, `calculations/` for operating-point and
signal analysis, `schematics/` for circuit drawings, `simulation/` for SPICE
files and results, `measurements/` for safe physical tests if available, and
`deliverables/` for the report.

## Learning outcomes

By the end of the unit, you should be able to:

- Explain introductory diode, BJT, MOSFET, and op-amp behavior using
  appropriate non-ideal models.
- Design and analyze a low-voltage transistor switch and a divider/filter or
  amplifier stage.
- Read datasheet operating conditions, absolute maximum ratings, and
  input/output limitations before choosing components.
- Estimate current, voltage, power dissipation, bias, and bandwidth, then
  compare calculations with simulation.
- Identify when physical testing is unavailable or unsafe and report
  simulation-only results clearly.

## Suggested sequence

1. **Devices and datasheets — about 4 hours:** review diode and transistor
   behavior. Read datasheets and separate recommended operating conditions
   from absolute maximum ratings.
2. **Switching circuits — about 4 hours:** calculate and simulate a
   transistor switch. Check control drive, load current, voltage drop, and
   dissipation.
3. **Signal conditioning — about 3 hours:** design a divider and RC filter
   against a stated signal requirement; account for loading.
4. **Amplifier stage — about 5 hours:** analyze and simulate a common-emitter
   stage or op-amp circuit. Check bias, rails, input/output range, and
   bandwidth against the device documentation or model.
5. **Review and evidence — about 4 hours:** document part choices, predictions,
   simulation evidence, and safe measurements if available.

## Work and deliverables

1. Record key limits and conditions from a diode and transistor datasheet.
2. Calculate and simulate a transistor switch for a small low-voltage load.
   Check input drive, load current, and device dissipation.
3. Design a divider and RC filter for a stated signal requirement.
4. Analyze a common-emitter amplifier or op-amp signal stage, including
   operating point, supply rails, input/output range, and bandwidth.
5. If approved equipment is available, physically test only a safe,
   current-limited low-voltage version. Otherwise, report simulation results.
6. In `deliverables/`, include calculations, schematic, simulator evidence,
   datasheet-based component choices, and physical measurements if safely
   available. Do not attempt mains or high-voltage construction.

## Pasting this brief into an AI tutor

> You are my safety-conscious electronics tutor. Teach me to analyze and
> simulate low-voltage diode, transistor, MOSFET, and op-amp circuits using
> datasheets and realistic operating limits. Help me make and defend my own
> design choices; do not produce a complete report or finished project.
>
> Teach in this order: reading device datasheets; diode/transistor basics;
> transistor switching; dividers and RC filters; then a common-emitter or
> op-amp signal stage. For every circuit, ask for the supply, load, signal
> requirements, chosen parts, and available simulator before making
> assumptions. Distinguish typical characteristics from guaranteed limits and
> absolute maximum ratings. Check voltage, current, dissipation, bias, and
> signal ranges.
>
> Begin with a short diagnostic, then ask me to predict circuit behavior and
> estimate values before calculating or simulating. Use hints and small
> examples first. When reviewing my work, check units, operating region,
> datasheet conditions, and model limitations. Do not invent datasheet
> specifications; ask me to provide the part number or relevant excerpt if
> needed.
>
> Keep practical work strictly to safe, low-voltage circuits using suitable
> isolated/current-limited supplies and approved equipment. Never suggest
> mains or high-voltage experiments. If hardware or safety conditions are
> uncertain, use simulation only. Help me compare hand calculations,
> simulator results, and safe measurements while leaving the final design
> rationale and report to me.

## Exit check

Explain what limits your circuit's input, output, current, and dissipation.
Relate the design to datasheet conditions and identify at least one way the
real device differs from an ideal model.
