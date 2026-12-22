[Overview](../README.md)　 ·　 [By task](../briefs/README.md)　 ·　 [Compare](../compare.md)　 ·　 [Pilot & licensing](../pilot.md)　 ·　 [Forum](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)

# Choose an application

**Results**　[PyBaMM](../results/pybamm.md)　 ·　 [COMSOL](../results/comsol.md)　 ·　 [Siemens](../results/siemens.md)　 ·　 [Ionworks](../results/ionworks.md)

Select an engineering task to see its evaluation plan or a technology to open its results. P1 through P5 are standalone options. P6 combines P3 and P4. The recommended starting points reflect the workloads we can evaluate today.

| Engineering task | Integration options | Suggested starting point |
| --- | --- | --- |
| [Dynamic load replay](../teams/siemens.md) | [P1](P1-Model-Accuracy.md) · [P3](P3-Particle-Solver.md) · [P4](P4-Electrolyte-Transport.md) · [P5](P5-State-Diagnostics.md) · [P6](P3-P4-Integrated-Engine.md) | P4 |
| [Voltage sampling and reporting](../teams/comsol.md) | [P1](P1-Model-Accuracy.md) · [P2](P2-Solver-Verification.md) · [P3](P3-Particle-Solver.md) · [P4](P4-Electrolyte-Transport.md) · [P6](P3-P4-Integrated-Engine.md) | P1 |
| [State identification and solver reuse](../teams/ionworks.md) | [P1](P1-Model-Accuracy.md) · [P2](P2-Solver-Verification.md) · [P3](P3-Particle-Solver.md) · [P4](P4-Electrolyte-Transport.md) · [P5](P5-State-Diagnostics.md) · [P6](P3-P4-Integrated-Engine.md) | P5 and P3 |
| [Solver verification and speed](../teams/pybamm.md) | [P2](P2-Solver-Verification.md) · [P3](P3-Particle-Solver.md) · [P4](P4-Electrolyte-Transport.md) · [P6](P3-P4-Integrated-Engine.md) | P2 and P3 |
| [BMS accuracy and repeat tests](../teams/battery-teams.md) | [P1](P1-Model-Accuracy.md) · [P5](P5-State-Diagnostics.md) | P1 and P5 |
| [Diagnostics, reconditioning and second life](../teams/battery-teams.md) | [P5](P5-State-Diagnostics.md) | P5 |

## Suggested first evaluations

| Platform | Relevant workflow | Proposed evaluation |
| --- | --- | --- |
| [Siemens Simcenter](../teams/siemens.md) | [Amesim](https://blogs.sw.siemens.com/simcenter/discover-battery-electrochemical-modeling-in-simcenter-amesim/) supports P2D and SPMe models. [Battery Design Studio](https://www.siemens.com/en-us/products/simcenter/fluids-thermal-simulation/battery-design-studio/) covers cell design and performance. | Start with [P4 in Amesim](P4-Electrolyte-Transport.md#simcenter-amesim-comparison). Check one electrolyte potential trace first, then all eight loads. |
| [COMSOL](../teams/comsol.md) | The [Battery Design Module](https://www.comsol.com/battery-design-module) models electrodes and electrolyte. [Model Builder](https://www.comsol.com/comsol-multiphysics/model-builder) exports numerical results. | Start with P1 on 397 Samsung profiles. Compare P4 boundary concentrations and electrolyte potential at matched times. |
| [Ionworks](../teams/ionworks.md) | [Parameter identification](https://ionworks.com/solutions/train) and [simulation time series](https://docs.ionworks.com/simulate/simulating-commercial-protocols) support model evaluation. | Evaluate the P5 repeat protocol within agreed parameter bounds. Measure P3 setup and reuse separately. |
| [PyBaMM](../teams/pybamm.md) | [Open-source battery modeling](https://pybamm.org/) provides a direct software comparator. | Repeat P2 release checks and P3 timing tests on the same outputs and tolerance groups. Add P4 or P6 for transport or coupled simulation. |

For BMS teams, pair interval error checks with decisions about when to repeat a measurement. For diagnostic and second-life teams, start with the short follow-up test. Solver developers can begin with the P2 release checks.

**What the results cover.** We can run comparisons independently with access to a suitable model or a verified export under the same conditions. The product links document related capabilities. We have no paired runs from Siemens, COMSOL or Ionworks. A timing comparison requires separate wall-clock measurements.

## Technology briefs

**[P1 · Battery Model Accuracy & Error Control](P1-Model-Accuracy.md)**<br>
Detect voltage errors between reporting times and check whether a compact model stays within tolerance.

**[P2 · Battery Solver Verification & Benchmarking](P2-Solver-Verification.md)**<br>
Test solver releases against reference outputs and distinguish numerical failures from invalid data.

**[P3 · High-Speed Electrochemical Particle Solver](P3-Particle-Solver.md)**<br>
Compute diffusion, filling and reaction overpotential inside electrode particles.

**[P4 · Accelerated Electrolyte Transport Solver](P4-Electrolyte-Transport.md)**<br>
Calculate ion transport, boundary concentrations and the electrolyte contribution to voltage.

**[P5 · Battery State Identification & Diagnostics](P5-State-Diagnostics.md)**<br>
Identify particle states from short voltage records and choose follow-up measurements for ambiguous cases.

**[P6 · Integrated Electrochemical Simulation Engine](P3-P4-Integrated-Engine.md)**<br>
Combine P3 and P4 to calculate terminal voltage as electrode particles and electrolyte interact under changing loads.

---

### Partner forum

Which application or test should we cover next?

<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md"><img src="../media/discuss.png" alt="Join discussion" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml"><img src="../media/project.png" alt="Propose a project" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=suggestion.yml&amp;page=Team%20guide"><img src="../media/suggest.png" alt="Suggest an update" width="184"></a>

Everyone with access to this repository can read posts and replies. Use non-confidential examples. For sensitive details, [arrange a private discussion](../pilot.md#private-contact).

[All discussions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)　 ·　 [Project requests and suggestions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues)　 ·　 [Portfolio](../README.md)　 ·　 [View PDF](../Battery-Modeling-and-Diagnostics.pdf) · [Download PDF](https://github.com/invariant-research-lab/battery-modeling---diagnostics/raw/refs/heads/main/Battery-Modeling-and-Diagnostics.pdf)
