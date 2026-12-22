![Cell and BMS teams · Invariant Research Lab](../media/battery-teams.png)

[Overview](../README.md)　 ·　 [By task](../briefs/README.md)　 ·　 [Compare](../compare.md)　 ·　 [Pilot & licensing](../pilot.md)　 ·　 [Forum](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)

**Other applications**　[Siemens](../teams/siemens.md) · [COMSOL](../teams/comsol.md) · [Ionworks](../teams/ionworks.md) · [PyBaMM](../teams/pybamm.md)

**Jump to**　[P1](#p1)　 ·　 [P2](#p2)　 ·　 [P3](#p3)　 ·　 [P4](#p4)　 ·　 [P5](#p5)　 ·　 [P6](#p6)

### When is a second test worth running?

For cell manufacturers, battery management system developers, reconditioning and second-life teams, we propose two starting points. **P1** checks what a reporting schedule can miss. **P5** evaluates whether a short record supports a decision.

| Decision | Relevant evidence |
| --- | --- |
| Accept a compact model | In 1,600 simulated stress intervals, 101 samples per interval missed one of 689 hidden breaches. The audit identified all 689. |
| Extend a test | On 360 new simulations, 286 records met both targets at 36 observations and 359 did so at 69. |
| Refer an uncertain record | In 1,880 screening cases, 416 were correctly sent for review. |

Samsung and LG records supplied load inputs for numerical studies. The state diagnostics use simulated records. A physical-cell pilot needs its own reference measurements and acceptance criteria.

## Evaluation options

### P1

**[Battery Model Accuracy & Error Control](../briefs/P1-Model-Accuracy.md)**　·　Choose a reporting interval and a voltage error budget.

Same task　[Siemens](../teams/siemens.md#p1) · [COMSOL](../teams/comsol.md#p1) · [Ionworks](../teams/ionworks.md#p1) · [PyBaMM](../teams/pybamm.md#p1)　 ·　 [Discuss P1](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p1)　 ·　 [Propose P1](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P1)

### P5

**[Battery State Identification & Diagnostics](../briefs/P5-State-Diagnostics.md)**　·　Define the shortest follow-up that still supports a reliable decision.

Same task　[Siemens](../teams/siemens.md#p5) · [COMSOL](../teams/comsol.md#p5) · [Ionworks](../teams/ionworks.md#p5) · [PyBaMM](../teams/pybamm.md#p5)　 ·　 [Discuss P5](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p5)　 ·　 [Propose P5](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P5)

### P2

**[Battery Solver Verification & Benchmarking](../briefs/P2-Solver-Verification.md)**　·　Check whether software updates change pass and review decisions.

Same task　[Siemens](../teams/siemens.md#p2) · [COMSOL](../teams/comsol.md#p2) · [Ionworks](../teams/ionworks.md#p2) · [PyBaMM](../teams/pybamm.md#p2)　 ·　 [Discuss P2](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p2)　 ·　 [Propose P2](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P2)

### P3

**[High-Speed Electrochemical Particle Solver](../briefs/P3-Particle-Solver.md)**　·　Measure performance under the intended computing budget.

Same task　[Siemens](../teams/siemens.md#p3) · [COMSOL](../teams/comsol.md#p3) · [Ionworks](../teams/ionworks.md#p3) · [PyBaMM](../teams/pybamm.md#p3)　 ·　 [Discuss P3](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p3)　 ·　 [Propose P3](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P3)

### P4

**[Accelerated Electrolyte Transport Solver](../briefs/P4-Electrolyte-Transport.md)**　·　Supply a representative load and agree on the required observable.

Same task　[Siemens](../teams/siemens.md#p4) · [COMSOL](../teams/comsol.md#p4) · [Ionworks](../teams/ionworks.md#p4) · [PyBaMM](../teams/pybamm.md#p4)　 ·　 [Discuss P4](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p4)　 ·　 [Propose P4](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P4)

### P6

**[Integrated Electrochemical Simulation Engine](../briefs/P3-P4-Integrated-Engine.md)**　·　Compare terminal voltage against an agreed cell reference.

Same task　[Siemens](../teams/siemens.md#p6) · [COMSOL](../teams/comsol.md#p6) · [Ionworks](../teams/ionworks.md#p6) · [PyBaMM](../teams/pybamm.md#p6)　 ·　 [Discuss P6](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p6)　 ·　 [Propose P6](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P6)


---

### P5 discussion

Which test or constraint would make this evaluation useful to you? For a different topic, choose its discussion above.

<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p5"><img src="../media/discuss.png" alt="Join discussion" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&amp;area=P5"><img src="../media/project.png" alt="Propose a project" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=suggestion.yml&amp;page=Cell%20and%20BMS%20teams"><img src="../media/suggest.png" alt="Suggest an update" width="184"></a>

Everyone with access to this repository can read posts and replies. Use non-confidential examples. For sensitive details, [arrange a private discussion](../pilot.md#private-contact).

[All discussions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)　 ·　 [Project requests and suggestions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues)　 ·　 [Portfolio](../README.md)　 ·　 [View PDF](../Battery-Modeling-and-Diagnostics.pdf) · [Download PDF](https://github.com/invariant-research-lab/battery-modeling---diagnostics/raw/refs/heads/main/Battery-Modeling-and-Diagnostics.pdf)
