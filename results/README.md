[Overview](../README.md)　 ·　 [Technology guide](../briefs/README.md)　 ·　 [Request Evaluation Access](../ACCESS.md)

# Explore selected results

**[Download the interactive explorer](https://github.com/invariant-research-lab/battery-modeling---diagnostics/raw/refs/heads/main/demos/Selected-Results.zip)** · Extract the archive and open **Battery-Explorer.html** in a browser. The charts work offline. Select a technology and change the observation plan or workload.

## Six questions to try

| Technology | Question | Example |
| --- | --- | --- |
| [P1 · Model accuracy](../demos/p1/README.md) | Can every sample pass while an interval fails? | Compare the 1 ms grid and the recorded peak at 6.52 ms. |
| [P2 · Verification](pybamm.md#release-checks) | How close did each implementation get to the limit? | Switch between the 1 µV and 5 µV groups. |
| [P3 · Particle simulation](pybamm.md#timing) | What changes when the current reverses? | Compare two selected timings, then check the [effect of reuse](pybamm.md#repeated-calculations). |
| [P4 · Electrolyte transport](../briefs/P4-Electrolyte-Transport.md) | Which solver meets the accuracy target with less runtime? | Compare the time and sampled peak error on eight loads. |
| [P5 · State identification](ionworks.md#case-38) | When is one more test worth running? | Explore four reading plans and a separate repeat experiment. |
| [P6 · Coupled model](../briefs/P3-P4-Integrated-Engine.md) | How does the choice of reference change the speed ratio? | Compare full and optimized reference timings on the same 14 profiles. |

## Evidence by platform

- [PyBaMM](pybamm.md) · Direct measurements on matched particle problems.
- [COMSOL](comsol.md) · Reporting checks on archived curves, plus local numerical studies.
- [Siemens Simcenter](siemens.md) · Local replay of current histories and a proposed Amesim comparison.
- [Ionworks](ionworks.md) · Local diagnostic tests and a proposed paired evaluation.

Only the PyBaMM comparisons use matched runs against the named software. The other studies do not establish native platform speed or accuracy. The interactive views display selected recorded results. They do not execute the underlying solvers.

[View the full evaluation options](../ACCESS.md) · [Select a task](../briefs/README.md) · [Evaluation license](../LICENSE.md)
