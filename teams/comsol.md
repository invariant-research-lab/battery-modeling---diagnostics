![COMSOL · Invariant Research Lab](../media/comsol.png)

[Overview](../README.md)　 ·　 [By task](../briefs/README.md)　 ·　 [Compare](../compare.md)　 ·　 [Pilot & licensing](../pilot.md)　 ·　 [Forum](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)

**Other applications**　[Siemens](../teams/siemens.md) · [Ionworks](../teams/ionworks.md) · [PyBaMM](../teams/pybamm.md) · [Cell & BMS](../teams/battery-teams.md)

**[Results · Reporting, electrolyte and coupled-cell checks](../results/comsol.md)**

**Jump to**　[P1](#p1)　 ·　 [P2](#p2)　 ·　 [P3](#p3)　 ·　 [P4](#p4)　 ·　 [P5](#p5)　 ·　 [P6](#p6)

### Can sparse reports hide an error?

Start with **P1**. Compare a compact model with a detailed reference at the same reporting times, then inspect the intervals between them. The proposed workload uses 397 Samsung 50E profiles. Our local checks cover 79,400 distinct intervals against each of two numerical references.

**R02**　·　Six archived COMSOL traces checked. Native P4 and P6 runs on matched loads remain open.

| First check | Proposed evaluation |
| --- | --- |
| P1 · Voltage | Export both voltage traces at sufficient resolution to evaluate peaks between reports. Match the definition of voltage and each reporting interval. |
| P4 · Electrolyte | Replay Mixed1 with the same current steps. Compare the potential difference across the electrolyte and record boundary concentrations separately. |
| Output | Keep the original result, time units, mesh, numerical tolerances and solver settings with each export. |

The [Battery Design Module](https://www.comsol.com/battery-design-module) covers electrode and electrolyte processes. [Model Builder](https://www.comsol.com/comsol-multiphysics/model-builder) supports numerical CSV export. A compatible export still requires matching the physical problem.

**[Compare Siemens and COMSOL on the same load](../compare.md#p4)**

## Evaluation options

### P1

**[Battery Model Accuracy & Error Control](../briefs/P1-Model-Accuracy.md)**　·　Check compact and detailed voltages between common reporting times. [Explore the simulated P1 example](../demos/p1/README.md).

Same task　[Siemens](../teams/siemens.md#p1) · [Ionworks](../teams/ionworks.md#p1) · [PyBaMM](../teams/pybamm.md#p1) · [Cell & BMS](../teams/battery-teams.md#p1)　 ·　 [Discuss P1](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p1)　 ·　 [Propose P1](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P1)

### P2

**[Battery Solver Verification & Benchmarking](../briefs/P2-Solver-Verification.md)**　·　Test release consistency on the same outputs and tolerance groups.

Same task　[Siemens](../teams/siemens.md#p2) · [Ionworks](../teams/ionworks.md#p2) · [PyBaMM](../teams/pybamm.md#p2) · [Cell & BMS](../teams/battery-teams.md#p2)　 ·　 [Discuss P2](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p2)　 ·　 [Propose P2](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P2)

### P3

**[High-Speed Electrochemical Particle Solver](../briefs/P3-Particle-Solver.md)**　·　Compare surface and mean filling under matched diffusion conditions.

Same task　[Siemens](../teams/siemens.md#p3) · [Ionworks](../teams/ionworks.md#p3) · [PyBaMM](../teams/pybamm.md#p3) · [Cell & BMS](../teams/battery-teams.md#p3)　 ·　 [Discuss P3](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p3)　 ·　 [Propose P3](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P3)

### P4

**[Accelerated Electrolyte Transport Solver](../briefs/P4-Electrolyte-Transport.md)**　·　Use a three-layer electrolyte with the prescribed load. Export both boundary potentials at the same times.

Same task　[Siemens](../teams/siemens.md#p4) · [Ionworks](../teams/ionworks.md#p4) · [PyBaMM](../teams/pybamm.md#p4) · [Cell & BMS](../teams/battery-teams.md#p4)　 ·　 [Discuss P4](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p4)　 ·　 [Propose P4](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P4)

### P6

**[Integrated Electrochemical Simulation Engine](../briefs/P3-P4-Integrated-Engine.md)**　·　Align cell settings and voltage definitions before scoring the coupled response.

Same task　[Siemens](../teams/siemens.md#p6) · [Ionworks](../teams/ionworks.md#p6) · [PyBaMM](../teams/pybamm.md#p6) · [Cell & BMS](../teams/battery-teams.md#p6)　 ·　 [Discuss P6](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p6)　 ·　 [Propose P6](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P6)

### P5

**[Battery State Identification & Diagnostics](../briefs/P5-State-Diagnostics.md)**　·　Compare the decisions supported by equivalent simulated records.

Same task　[Siemens](../teams/siemens.md#p5) · [Ionworks](../teams/ionworks.md#p5) · [PyBaMM](../teams/pybamm.md#p5) · [Cell & BMS](../teams/battery-teams.md#p5)　 ·　 [Discuss P5](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p5)　 ·　 [Propose P5](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P5)


---

### P1 discussion

Which test or constraint would make this evaluation useful to you? For a different topic, choose its discussion above.

<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p1"><img src="../media/discuss.png" alt="Join discussion" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&amp;area=P1"><img src="../media/project.png" alt="Propose a project" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=suggestion.yml&amp;page=COMSOL"><img src="../media/suggest.png" alt="Suggest an update" width="184"></a>

Everyone with access to this repository can read posts and replies. Use non-confidential examples. For sensitive details, [arrange a private discussion](../pilot.md#private-contact).

[All discussions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)　 ·　 [Project requests and suggestions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues)　 ·　 [Portfolio](../README.md)　 ·　 [View PDF](../Battery-Modeling-and-Diagnostics.pdf) · [Download PDF](https://github.com/invariant-research-lab/battery-modeling---diagnostics/raw/refs/heads/main/Battery-Modeling-and-Diagnostics.pdf)
