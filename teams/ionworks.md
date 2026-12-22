![Ionworks · Invariant Research Lab](../media/ionworks.png)

[Overview](../README.md)　 ·　 [By task](../briefs/README.md)　 ·　 [Compare](../compare.md)　 ·　 [Pilot & licensing](../pilot.md)　 ·　 [Forum](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)

**Other applications**　[Siemens](../teams/siemens.md) · [COMSOL](../teams/comsol.md) · [PyBaMM](../teams/pybamm.md) · [Cell & BMS](../teams/battery-teams.md)

**[Results · Short-record diagnostics and particle simulation](../results/ionworks.md)**

**Jump to**　[P1](#p1)　 ·　 [P2](#p2)　 ·　 [P3](#p3)　 ·　 [P4](#p4)　 ·　 [P5](#p5)　 ·　 [P6](#p6)

### Which observation would resolve an ambiguous state?

Start with **P5**. Two simulated particle states can fit one short record. We propose testing whether a follow-up measurement separates them within agreed bounds. For teams running many short simulations, add P3 to assess model setup and reuse.

**Simulated evidence ready**　·　**Ionworks comparison outstanding**

| Question | Local result |
| --- | --- |
| Same 36 readings | 193 of 240 records met both targets after refinement, up from 63 |
| Separate follow-up experiment | Four extra readings over 14 seconds resolved 38 of 38 cases. A redesigned 140-second follow-up also resolved all 38. |
| Varying background | 141 of 141 new ambiguous pairs separated on repeat, up from 34 |

[Ionworks Train](https://ionworks.com/solutions/train) describes parameter identification workflows. Choose an equivalent state and decision criterion before comparing results. [Studio simulation exports](https://docs.ionworks.com/simulate/simulating-commercial-protocols) provide a starting point for matching time series.

## Evaluation options

### P1

**[Battery Model Accuracy & Error Control](../briefs/P1-Model-Accuracy.md)**　·　Audit fitted voltage trajectories between observation times.

Same task　[Siemens](../teams/siemens.md#p1) · [COMSOL](../teams/comsol.md#p1) · [PyBaMM](../teams/pybamm.md#p1) · [Cell & BMS](../teams/battery-teams.md#p1)　 ·　 [Discuss P1](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p1)　 ·　 [Propose P1](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P1)

### P2

**[Battery Solver Verification & Benchmarking](../briefs/P2-Solver-Verification.md)**　·　Compare consistent outputs across solver or parameter changes.

Same task　[Siemens](../teams/siemens.md#p2) · [COMSOL](../teams/comsol.md#p2) · [PyBaMM](../teams/pybamm.md#p2) · [Cell & BMS](../teams/battery-teams.md#p2)　 ·　 [Discuss P2](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p2)　 ·　 [Propose P2](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P2)

### P3

**[High-Speed Electrochemical Particle Solver](../briefs/P3-Particle-Solver.md)**　·　Separate model creation, preparation and reuse in batch simulations.

Same task　[Siemens](../teams/siemens.md#p3) · [COMSOL](../teams/comsol.md#p3) · [PyBaMM](../teams/pybamm.md#p3) · [Cell & BMS](../teams/battery-teams.md#p3)　 ·　 [Discuss P3](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p3)　 ·　 [Propose P3](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P3)

### P4

**[Accelerated Electrolyte Transport Solver](../briefs/P4-Electrolyte-Transport.md)**　·　Check whether both boundary potentials and the applied current can be exported.

Same task　[Siemens](../teams/siemens.md#p4) · [COMSOL](../teams/comsol.md#p4) · [PyBaMM](../teams/pybamm.md#p4) · [Cell & BMS](../teams/battery-teams.md#p4)　 ·　 [Discuss P4](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p4)　 ·　 [Propose P4](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P4)

### P5

**[Battery State Identification & Diagnostics](../briefs/P5-State-Diagnostics.md)**　·　Agree on parameter bounds and a repeat test that distinguishes competing states.

Same task　[Siemens](../teams/siemens.md#p5) · [COMSOL](../teams/comsol.md#p5) · [PyBaMM](../teams/pybamm.md#p5) · [Cell & BMS](../teams/battery-teams.md#p5)　 ·　 [Discuss P5](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p5)　 ·　 [Propose P5](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P5)

### P6

**[Integrated Electrochemical Simulation Engine](../briefs/P3-P4-Integrated-Engine.md)**　·　Match the coupled response under the same load and initial state.

Same task　[Siemens](../teams/siemens.md#p6) · [COMSOL](../teams/comsol.md#p6) · [PyBaMM](../teams/pybamm.md#p6) · [Cell & BMS](../teams/battery-teams.md#p6)　 ·　 [Discuss P6](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p6)　 ·　 [Propose P6](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P6)


---

### P5 discussion

Which test or constraint would make this evaluation useful to you? For a different topic, choose its discussion above.

<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p5"><img src="../media/discuss.png" alt="Join discussion" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&amp;area=P5"><img src="../media/project.png" alt="Propose a project" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=suggestion.yml&amp;page=Ionworks"><img src="../media/suggest.png" alt="Suggest an update" width="184"></a>

Everyone with access to this repository can read posts and replies. Use non-confidential examples. For sensitive details, [arrange a private discussion](../pilot.md#private-contact).

[All discussions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)　 ·　 [Project requests and suggestions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues)　 ·　 [Portfolio](../README.md)　 ·　 [View PDF](../Battery-Modeling-and-Diagnostics.pdf) · [Download PDF](https://github.com/invariant-research-lab/battery-modeling---diagnostics/raw/refs/heads/main/Battery-Modeling-and-Diagnostics.pdf)
