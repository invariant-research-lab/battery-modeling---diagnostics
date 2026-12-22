![Siemens Simcenter · Invariant Research Lab](../media/siemens.png)

[Overview](../README.md)　 ·　 [By task](../briefs/README.md)　 ·　 [Compare](../compare.md)　 ·　 [Pilot & licensing](../pilot.md)　 ·　 [Forum](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)

**Other applications**　[COMSOL](../teams/comsol.md) · [Ionworks](../teams/ionworks.md) · [PyBaMM](../teams/pybamm.md) · [Cell & BMS](../teams/battery-teams.md)

**[Results · Current replay on eight dynamic loads](../results/siemens.md)**

**Jump to**　[P1](#p1)　 ·　 [P2](#p2)　 ·　 [P3](#p3)　 ·　 [P4](#p4)　 ·　 [P5](#p5)　 ·　 [P6](#p6)

### Can a dynamic load be replayed faithfully?

We propose a first comparison in **Simcenter Amesim** using the [Battery Cycler](https://blogs.sw.siemens.com/simcenter/simcenter-amesim-battery-cycler/) in the Electric Storage library. It can drive charge, discharge, rest and dynamic cycles, including profiles imported from `.data` files.

**Local P4 results ready**　·　**Amesim run outstanding**

| First check | Proposed evaluation |
| --- | --- |
| Load | Samsung 30T Mixed1, 6,480 intervals and 6,481 samples including the initial point |
| Signal | Match the current sign and units. If the input uses amperes, agree on the active area before converting the current density. Preserve steps and verify the applied current. |
| Output | Compare the potential difference between the two electrolyte boundaries immediately before each current change. |
| Decision | If the isolated problem matches, extend to all eight profiles. If only a coupled model is available, evaluate cell voltage separately under P6. |

The [Amesim P2D and SPMe overview](https://blogs.sw.siemens.com/simcenter/discover-battery-electrochemical-modeling-in-simcenter-amesim/) describes a 5 Ah cell example using Chen parameters. The isolated electrolyte comparison needs separate confirmation. The archived profiles have yet to be imported into Amesim.

**[Compare Siemens and COMSOL on the same load](../compare.md#p4)**

## Evaluation options

### P1

**[Battery Model Accuracy & Error Control](../briefs/P1-Model-Accuracy.md)**　·　Export detailed voltage traces to audit peaks under changing loads.

Same task　[COMSOL](../teams/comsol.md#p1) · [Ionworks](../teams/ionworks.md#p1) · [PyBaMM](../teams/pybamm.md#p1) · [Cell & BMS](../teams/battery-teams.md#p1)　 ·　 [Discuss P1](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p1)　 ·　 [Propose P1](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P1)

### P3

**[High-Speed Electrochemical Particle Solver](../briefs/P3-Particle-Solver.md)**　·　Measure setup and repeated particle calculations under the same load.

Same task　[COMSOL](../teams/comsol.md#p3) · [Ionworks](../teams/ionworks.md#p3) · [PyBaMM](../teams/pybamm.md#p3) · [Cell & BMS](../teams/battery-teams.md#p3)　 ·　 [Discuss P3](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p3)　 ·　 [Propose P3](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P3)

### P4

**[Accelerated Electrolyte Transport Solver](../briefs/P4-Electrolyte-Transport.md)**　·　Replay the stepped current. Confirm that the model can isolate electrolyte transport and report the required boundary difference.

Same task　[COMSOL](../teams/comsol.md#p4) · [Ionworks](../teams/ionworks.md#p4) · [PyBaMM](../teams/pybamm.md#p4) · [Cell & BMS](../teams/battery-teams.md#p4)　 ·　 [Discuss P4](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p4)　 ·　 [Propose P4](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P4)

### P5

**[Battery State Identification & Diagnostics](../briefs/P5-State-Diagnostics.md)**　·　Test whether a changed load sequence separates competing particle states.

Same task　[COMSOL](../teams/comsol.md#p5) · [Ionworks](../teams/ionworks.md#p5) · [PyBaMM](../teams/pybamm.md#p5) · [Cell & BMS](../teams/battery-teams.md#p5)　 ·　 [Discuss P5](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p5)　 ·　 [Propose P5](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P5)

### P6

**[Integrated Electrochemical Simulation Engine](../briefs/P3-P4-Integrated-Engine.md)**　·　Use a separate coupled-cell test with matched geometry, parameters and initial state.

Same task　[COMSOL](../teams/comsol.md#p6) · [Ionworks](../teams/ionworks.md#p6) · [PyBaMM](../teams/pybamm.md#p6) · [Cell & BMS](../teams/battery-teams.md#p6)　 ·　 [Discuss P6](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p6)　 ·　 [Propose P6](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P6)

### P2

**[Battery Solver Verification & Benchmarking](../briefs/P2-Solver-Verification.md)**　·　Verify release outputs around changes of current direction.

Same task　[COMSOL](../teams/comsol.md#p2) · [Ionworks](../teams/ionworks.md#p2) · [PyBaMM](../teams/pybamm.md#p2) · [Cell & BMS](../teams/battery-teams.md#p2)　 ·　 [Discuss P2](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p2)　 ·　 [Propose P2](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P2)


---

### P4 discussion

Which test or constraint would make this evaluation useful to you? For a different topic, choose its discussion above.

<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p4"><img src="../media/discuss.png" alt="Join discussion" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&amp;area=P4"><img src="../media/project.png" alt="Propose a project" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=suggestion.yml&amp;page=Siemens%20Simcenter"><img src="../media/suggest.png" alt="Suggest an update" width="184"></a>

Everyone with access to this repository can read posts and replies. Use non-confidential examples. For sensitive details, [arrange a private discussion](../pilot.md#private-contact).

[All discussions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)　 ·　 [Project requests and suggestions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues)　 ·　 [Portfolio](../README.md)　 ·　 [View PDF](../Battery-Modeling-and-Diagnostics.pdf) · [Download PDF](https://github.com/invariant-research-lab/battery-modeling---diagnostics/raw/refs/heads/main/Battery-Modeling-and-Diagnostics.pdf)
