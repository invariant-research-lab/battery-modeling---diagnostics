![PyBaMM · Invariant Research Lab](../media/pybamm.png)

[Overview](../README.md)　 ·　 [By task](../briefs/README.md)　 ·　 [Compare](../compare.md)　 ·　 [Pilot & licensing](../pilot.md)　 ·　 [Forum](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)

**Other applications**　[Siemens](../teams/siemens.md) · [COMSOL](../teams/comsol.md) · [Ionworks](../teams/ionworks.md) · [Cell & BMS](../teams/battery-teams.md)

**[Results · 42 matched particle benchmarks](../results/pybamm.md)**

**Jump to**　[P1](#p1)　 ·　 [P2](#p2)　 ·　 [P3](#p3)　 ·　 [P4](#p4)　 ·　 [P5](#p5)　 ·　 [P6](#p6)

### Review archived solver comparisons

Start with **P2** for release verification or **P3** for particle performance. Direct local comparisons are available for both. [PyBaMM](https://pybamm.org/) is the software comparator. These runs describe specific workloads.

| Question | Measured result |
| --- | --- |
| Did the solver meet the tolerance? | Both implementations met their specified limits. Our peak errors were lower on three outputs across 42 of 42 configurations. |
| What did model setup cost? | On 12 LG M50 windows with minute inputs, the median paired ratio was 5.46× including setup and 1.004× with response reuse. |
| Does input resolution matter? | With one-second inputs the corresponding ratios were 5.22× and 0.992×. PyBaMM was slightly faster on reuse. |

For a new release, retain the input, requested outputs, solver version, settings and timing boundary. Compare direct evaluation and cached responses separately.

## Evaluation options

### P2

**[Battery Solver Verification & Benchmarking](../briefs/P2-Solver-Verification.md)**　·　Review matched surface filling, mean filling and overpotential, including both sides of a current reversal.

Same task　[Siemens](../teams/siemens.md#p2) · [COMSOL](../teams/comsol.md#p2) · [Ionworks](../teams/ionworks.md#p2) · [Cell & BMS](../teams/battery-teams.md#p2)　 ·　 [Discuss P2](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p2)　 ·　 [Propose P2](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P2)

### P3

**[High-Speed Electrochemical Particle Solver](../briefs/P3-Particle-Solver.md)**　·　Review setup and reuse separately on matched input histories.

Same task　[Siemens](../teams/siemens.md#p3) · [COMSOL](../teams/comsol.md#p3) · [Ionworks](../teams/ionworks.md#p3) · [Cell & BMS](../teams/battery-teams.md#p3)　 ·　 [Discuss P3](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p3)　 ·　 [Propose P3](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P3)

### P4

**[Accelerated Electrolyte Transport Solver](../briefs/P4-Electrolyte-Transport.md)**　·　Match the isolated electrolyte problem before comparing boundary potential differences.

Same task　[Siemens](../teams/siemens.md#p4) · [COMSOL](../teams/comsol.md#p4) · [Ionworks](../teams/ionworks.md#p4) · [Cell & BMS](../teams/battery-teams.md#p4)　 ·　 [Discuss P4](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p4)　 ·　 [Propose P4](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P4)

### P6

**[Integrated Electrochemical Simulation Engine](../briefs/P3-P4-Integrated-Engine.md)**　·　Compare a matched full-cell voltage trace across two load orders.

Same task　[Siemens](../teams/siemens.md#p6) · [COMSOL](../teams/comsol.md#p6) · [Ionworks](../teams/ionworks.md#p6) · [Cell & BMS](../teams/battery-teams.md#p6)　 ·　 [Discuss P6](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p6)　 ·　 [Propose P6](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P6)

### P1

**[Battery Model Accuracy & Error Control](../briefs/P1-Model-Accuracy.md)**　·　Compare compact model voltage with a detailed trace.

Same task　[Siemens](../teams/siemens.md#p1) · [COMSOL](../teams/comsol.md#p1) · [Ionworks](../teams/ionworks.md#p1) · [Cell & BMS](../teams/battery-teams.md#p1)　 ·　 [Discuss P1](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p1)　 ·　 [Propose P1](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P1)

### P5

**[Battery State Identification & Diagnostics](../briefs/P5-State-Diagnostics.md)**　·　Use simulated records with known states to assess repeat measurements.

Same task　[Siemens](../teams/siemens.md#p5) · [COMSOL](../teams/comsol.md#p5) · [Ionworks](../teams/ionworks.md#p5) · [Cell & BMS](../teams/battery-teams.md#p5)　 ·　 [Discuss P5](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p5)　 ·　 [Propose P5](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P5)


---

### P2 discussion

Which test or constraint would make this evaluation useful to you? For a different topic, choose its discussion above.

<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p2"><img src="../media/discuss.png" alt="Join discussion" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&amp;area=P2"><img src="../media/project.png" alt="Propose a project" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=suggestion.yml&amp;page=PyBaMM"><img src="../media/suggest.png" alt="Suggest an update" width="184"></a>

Everyone with access to this repository can read posts and replies. Use non-confidential examples. For sensitive details, [arrange a private discussion](../pilot.md#private-contact).

[All discussions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)　 ·　 [Project requests and suggestions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues)　 ·　 [Portfolio](../README.md)　 ·　 [View PDF](../Battery-Modeling-and-Diagnostics.pdf) · [Download PDF](https://github.com/invariant-research-lab/battery-modeling---diagnostics/raw/refs/heads/main/Battery-Modeling-and-Diagnostics.pdf)
