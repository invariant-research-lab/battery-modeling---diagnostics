[Overview](../README.md)　 ·　 [By task](../briefs/README.md)　 ·　 [Compare](../compare.md)　 ·　 [Pilot & licensing](../pilot.md)　 ·　 [Forum](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)

# Integrated Electrochemical Simulation Engine

Combine P3 and P4 to calculate terminal voltage as electrode particles and electrolyte interact under changing loads.

On 14 additional profiles, fast mode ran **2.56×** as fast as the full reference and **1.06×** as fast as the optimized reference.

## One voltage trace from two coupled solvers

P6 combines the [P3 particle solver](P3-Particle-Solver.md) and [P4 electrolyte solver](P4-Electrolyte-Transport.md). Each prepared run returns 200 voltage points over a 20-second load.

![Median times on 14 additional profiles. Full solver 83.36 ms, optimized solver 34.26 ms, P6 fast mode 32.34 ms.](P3-P4-Integrated-Engine.png)

The full and optimized reference solvers took 83.36 ms and 34.26 ms per profile. P6 took **32.34 ms in fast mode**. Speed ratios use paired profile timings. Fine mode took 70.94 ms on this workload.

| Mode | Numerical limit | Peak error on 14 additional profiles | Initial and additional profiles | Separate stress tests |
| --- | ---: | ---: | ---: | ---: |
| Fast | 100 µV | **63.64 µV** | 34 / 34 | 3 / 4 |
| Fine | 1 µV | **0.09172 µV** | 34 / 34 | 4 / 4 |

Both modes met their limits against the refined reference on all 20 initial and 14 additional profiles. On the separate stress series, fast mode reached 101.36 µV in one case.

## Why load order matters

Changing the order of the current while keeping net charge equal shifted the calculated voltage at **20 seconds** by **549 µV** with a uniform electrolyte and **757 µV** with a layered electrolyte. These are endpoint differences.

**Integration option.** Use one coupled engine when a simulation needs the terminal voltage response to electrode and electrolyte interactions. Benchmark fast and fine settings against the accuracy required by the intended workload.

**Application**　Evaluate the combined particle and electrolyte response at the cell terminals.

### Explore P6 integration options

[Siemens](../teams/siemens.md#p6) · [COMSOL](../teams/comsol.md#p6) · [Ionworks](../teams/ionworks.md#p6) · [PyBaMM](../teams/pybamm.md#p6) · [Cell & BMS](../teams/battery-teams.md#p6)

[Compare P6 evaluations](../compare.md#p6)

---

### P6 discussion

Which load history and voltage tolerance would make a coupled simulation useful?

<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p6"><img src="../media/discuss.png" alt="Join discussion" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&amp;area=P6"><img src="../media/project.png" alt="Propose a project" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=suggestion.yml&amp;page=P6"><img src="../media/suggest.png" alt="Suggest an update" width="184"></a>

Everyone with access to this repository can read posts and replies. Use non-confidential examples. For sensitive details, [arrange a private discussion](../pilot.md#private-contact).

[All discussions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)　 ·　 [Project requests and suggestions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues)　 ·　 [Portfolio](../README.md)　 ·　 [View PDF](../Battery-Modeling-and-Diagnostics.pdf) · [Download PDF](https://github.com/invariant-research-lab/battery-modeling---diagnostics/raw/refs/heads/main/Battery-Modeling-and-Diagnostics.pdf)
