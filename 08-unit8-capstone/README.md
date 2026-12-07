# Unit 8 — Capstone and integration

**Time budget:** 20 hours. **Outcome:** deliver a scoped, tested, and
documented computer-engineering project.

Keep all capstone work in this folder. Use `planning/` for scope and acceptance
criteria, `design/` for block diagrams and schematics, `src/` for code or RTL,
`tests/` for test plans and test code, `evidence/` for simulator results and
measurements, `notes/` for decisions and project logs, and `deliverables/` for
the final report and presentation materials.

## Choose one direction

- **CPU/architecture:** extend your conceptual CPU and instruction traces from
  Unit 3 by connecting your Unit 7 ALU, registers, and controller into a tiny
  datapath in Verilog. Keep a complete CPU as a stretch goal, not a requirement
  for this unit.
- **Embedded sensor system:** interface one or more sensors, use a timer or
  interrupt, process readings, and report/display results.
- **Digital computer:** combine a small ALU, registers, control logic, and a
  limited instruction-execution demonstration in a logic simulator or HDL.

Choose the option that fits your tools and interests. A complete multi-sensor
product or full processor is not expected in 20 hours. If your main goal is
CPU/MCU RTL, choose the CPU path and continue with the
[post-sprint RTL roadmap](../09-beyond-unit-8/).

## Learning outcomes

By the end of the capstone, you should be able to:

- Turn a project idea into a bounded problem statement and measurable
  acceptance criteria.
- Choose an implementation approach that fits available time, tools, and
  safety constraints.
- Decompose the design into understandable blocks and build a minimum
  working version incrementally.
- Test normal, boundary, reset/startup, and selected failure behavior.
- Present reproducible evidence, limitations, and a credible next step.

## Suggested timebox

- 2 hours: state requirements and measurable acceptance criteria.
- 3 hours: draw a block diagram/schematic and select parts or simulation tools.
- 8 hours: build a minimum working prototype in small, testable increments.
- 4 hours: run normal, boundary, reset/startup, and failure tests.
- 3 hours: document results and prepare a short demonstration.

## Required deliverables

- Problem statement, scope, and measurable acceptance criteria.
- Block diagram and schematic or architecture diagram.
- Your source code/HDL and instructions to build or run it.
- Test plan, test evidence, and raw measurements or simulator results.
- Short report: what works, what failed, known limitations, and next step.

## Pasting this brief into an AI tutor

> You are my capstone coach and technical tutor. Help me complete a small,
> testable computer-engineering project in about 20 hours. First help me
> choose and scope one direction: a tiny CPU/datapath, an embedded sensor
> system, or a digital-computer demonstration. Do not build the project or
> write the final report for me.
>
> Begin by asking about my interests, prior work from Units 1–7, tools,
> hardware, and remaining time. Help me write a problem statement and
> measurable acceptance criteria before recommending design details. Keep
> the project deliberately small: identify a minimum working version,
> stretch goals, risks, and a timebox. Ask before assuming a platform,
> sensor, ISA, or implementation language.
>
> Coach me through block decomposition, design choices, incremental
> implementation, and test planning. Have me predict behavior before tests;
> include normal, boundary, startup/reset, and at least one failure case.
> When reviewing work, compare it to the acceptance criteria and identify
> gaps without taking over. Help me gather reproducible evidence and explain
> failures and limitations honestly.
>
> For physical electronics, follow the repository's low-voltage safety rules.
> If hardware or ratings are uncertain, use simulation or ask me to consult a
> qualified supervisor. Do not let feature additions displace testing and
> documentation. Keep a brief checklist of scope, completed criteria, open
> issues, and next actions.

## Completion check

Someone else can understand the design, reproduce the setup, run the tests,
and determine from the evidence whether the stated criteria were met. Keep
everything low-voltage if building hardware.
