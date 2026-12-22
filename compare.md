![Compare evaluation plans across platforms](media/compare.png)

[Overview](README.md)　 ·　 [By task](briefs/README.md)　 ·　 [Compare](compare.md)　 ·　 [Pilot & licensing](pilot.md)　 ·　 [Forum](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)

## Evidence by platform

[Explore the charts and selected examples](results/README.md)

The figures in the technology briefs come from the lab. Only P2 and P3 include direct archived comparisons with PyBaMM. [COMSOL R02](results/comsol.md) checks archived reports and separate local calculations. Native matched runs with COMSOL, [Siemens](results/siemens.md) and [Ionworks](results/ionworks.md) remain open.

[P1 Accuracy](#p1)　 ·　 [P2 Verification](#p2)　 ·　 [P3 Particles](#p3)　 ·　 [P4 Electrolyte](#p4)　 ·　 [P5 Diagnostics](#p5)　 ·　 [P6 Coupled engine](#p6)

## P4

**[P4 · Accelerated Electrolyte Transport Solver](briefs/P4-Electrolyte-Transport.md)**

The accelerated grid’s peak error was **46.4 times** ours on eight Samsung 30T profiles.

> **Siemens and COMSOL on one load.** The Samsung 30T Mixed1 test has 6,481 samples. Preserve the current steps and sign. Compare the potential at the right electrolyte boundary relative to the left at the same times. A terminal voltage test belongs under P6.

| Eight-profile series | Invariant Research Lab | Siemens Amesim | COMSOL |
| --- | ---: | ---: | ---: |
| Samples | 53,032 | Awaiting run | Awaiting run |
| Largest sampled error | 0.000705 µV | — | — |
| Profiles within 0.05 µV | 8 / 8 | — | — |

[Review the independent local finite element check](results/comsol.md#electrolyte) and [the Siemens input replay](results/siemens.md#voltage-sensitivity). In the local replay, changing the shape of the applied current shifted the electrolyte potential by 1.301 mV on Mixed1 at its largest difference.

The 70.9× figure compares the limit to our peak error. The 46.4× factor compares errors with a local accelerated grid. Neither measures vendor performance.

| Platform or application | Evaluation | Status |
| --- | --- | --- |
| [Siemens](teams/siemens.md#p4) | Replay the stepped current. Confirm that the model can isolate electrolyte transport and report the required boundary difference. | No paired run |
| [COMSOL](teams/comsol.md#p4) | Use a three-layer electrolyte with the prescribed load. Export both boundary potentials at the same times. | No paired run |
| [Ionworks](teams/ionworks.md#p4) | Check whether both boundary potentials and the applied current can be exported. | No paired run |
| [PyBaMM](teams/pybamm.md#p4) | Match the isolated electrolyte problem before comparing boundary potential differences. | No paired run |
| [Cell & BMS](teams/battery-teams.md#p4) | Supply a representative load and agree on the required observable. | Proposed pilot |

[Discuss P4](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p4)　 ·　 [Propose a P4 project](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P4)　 ·　 [Back to platform guide](#evidence-by-platform)

## P1

**[P1 · Battery Model Accuracy & Error Control](briefs/P1-Model-Accuracy.md)**

**689 of 689** hidden breaches detected across 1,600 simulated stress intervals. Endpoint checks found none. [Inspect the missed peak](demos/p1/README.md).

| Platform or application | Evaluation | Status |
| --- | --- | --- |
| [Siemens](teams/siemens.md#p1) | Export detailed voltage traces to audit peaks under changing loads. | No paired run |
| [COMSOL](teams/comsol.md#p1) | Check compact and detailed voltages between common reporting times. | No paired run |
| [Ionworks](teams/ionworks.md#p1) | Audit fitted voltage trajectories between observation times. | No paired run |
| [PyBaMM](teams/pybamm.md#p1) | Compare compact model voltage with a detailed trace. | No paired run |
| [Cell & BMS](teams/battery-teams.md#p1) | Choose a reporting interval and a voltage error budget. | Proposed pilot |

[Discuss P1](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p1)　 ·　 [Propose a P1 project](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P1)　 ·　 [Back to platform guide](#evidence-by-platform)

## P2

[Open the direct PyBaMM results and selected timings](results/pybamm.md)

**[P2 · Battery Solver Verification & Benchmarking](briefs/P2-Solver-Verification.md)**

**42 of 42** configurations had lower peak errors on all three outputs than the archived PyBaMM runs. Both solvers met the limits.

| Platform or application | Evaluation | Status |
| --- | --- | --- |
| [Siemens](teams/siemens.md#p2) | Verify release outputs around changes of current direction. | No paired run |
| [COMSOL](teams/comsol.md#p2) | Test release consistency on the same outputs and tolerance groups. | No paired run |
| [Ionworks](teams/ionworks.md#p2) | Compare consistent outputs across solver or parameter changes. | No paired run |
| [PyBaMM](teams/pybamm.md#p2) | Review matched surface filling, mean filling and overpotential, including both sides of a current reversal. | Archived comparison |
| [Cell & BMS](teams/battery-teams.md#p2) | Check whether software updates change pass and review decisions. | Proposed pilot |

[Discuss P2](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p2)　 ·　 [Propose a P2 project](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P2)　 ·　 [Back to platform guide](#evidence-by-platform)

## P3

**[P3 · High-Speed Electrochemical Particle Solver](briefs/P3-Particle-Solver.md)**

**17.90×** the speed of direct PyBaMM-based evaluation on 1,167 windows and **1.007×** with response reuse.

| Platform or application | Evaluation | Status |
| --- | --- | --- |
| [Siemens](teams/siemens.md#p3) | Measure setup and repeated particle calculations under the same load. | No paired run |
| [COMSOL](teams/comsol.md#p3) | Compare surface and mean filling under matched diffusion conditions. | No paired run |
| [Ionworks](teams/ionworks.md#p3) | Separate model creation, preparation and reuse in batch simulations. | No paired run |
| [PyBaMM](teams/pybamm.md#p3) | Review setup and reuse separately on matched input histories. | Archived comparison |
| [Cell & BMS](teams/battery-teams.md#p3) | Measure performance under the intended computing budget. | Proposed pilot |

[Discuss P3](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p3)　 ·　 [Propose a P3 project](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P3)　 ·　 [Back to platform guide](#evidence-by-platform)

## P5

**[P5 · Battery State Identification & Diagnostics](briefs/P5-State-Diagnostics.md)**

**141 of 141** new ambiguous pairs separated on repeat, up from 34 with the earlier protocol in simulations. [Case 38](results/ionworks.md#case-38) illustrates why a second load can distinguish two states that remain compatible with 69 readings.

| Platform or application | Evaluation | Status |
| --- | --- | --- |
| [Siemens](teams/siemens.md#p5) | Test whether a changed load sequence separates competing particle states. | No paired run |
| [COMSOL](teams/comsol.md#p5) | Compare the decisions supported by equivalent simulated records. | No paired run |
| [Ionworks](teams/ionworks.md#p5) | Agree on parameter bounds and a repeat test that distinguishes competing states. | No paired run |
| [PyBaMM](teams/pybamm.md#p5) | Use simulated records with known states to assess repeat measurements. | No paired run |
| [Cell & BMS](teams/battery-teams.md#p5) | Define the shortest follow-up that still supports a reliable decision. | Proposed pilot |

[Discuss P5](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p5)　 ·　 [Propose a P5 project](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P5)　 ·　 [Back to platform guide](#evidence-by-platform)

## P6

[Review all 48 coupled windows and the three Fast exceptions](results/comsol.md#coupled-cell)

**[P6 · Integrated Electrochemical Simulation Engine](briefs/P3-P4-Integrated-Engine.md)**

**2.56×** the speed of the full reference and **1.06×** the speed of the optimized reference in fast mode.

| Platform or application | Evaluation | Status |
| --- | --- | --- |
| [Siemens](teams/siemens.md#p6) | Use a separate coupled-cell test with matched geometry, parameters and initial state. | No paired run |
| [COMSOL](teams/comsol.md#p6) | Align cell settings and voltage definitions before scoring the coupled response. | No paired run |
| [Ionworks](teams/ionworks.md#p6) | Match the coupled response under the same load and initial state. | No paired run |
| [PyBaMM](teams/pybamm.md#p6) | Compare a matched full-cell voltage trace across two load orders. | No paired run |
| [Cell & BMS](teams/battery-teams.md#p6) | Compare terminal voltage against an agreed cell reference. | Proposed pilot |

[Discuss P6](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p6)　 ·　 [Propose a P6 project](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P6)　 ·　 [Back to platform guide](#evidence-by-platform)


---

### Partner forum

Propose a common reference, an output or a missing test condition.

<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md"><img src="media/discuss.png" alt="Join discussion" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml"><img src="media/project.png" alt="Propose a project" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=suggestion.yml&amp;page=Comparison%20guide"><img src="media/suggest.png" alt="Suggest an update" width="184"></a>

Everyone with access to this repository can read posts and replies. Use non-confidential examples. For sensitive details, [arrange a private discussion](pilot.md#private-contact).

[All discussions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)　 ·　 [Project requests and suggestions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues)　 ·　 [Portfolio](README.md)　 ·　 [View PDF](Battery-Modeling-and-Diagnostics.pdf) · [Download PDF](https://github.com/invariant-research-lab/battery-modeling---diagnostics/raw/refs/heads/main/Battery-Modeling-and-Diagnostics.pdf)
