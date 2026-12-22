[Overview](../README.md)　 ·　 [By task](../briefs/README.md)　 ·　 [Compare](../compare.md)　 ·　 [Pilot & licensing](../pilot.md)　 ·　 [Forum](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)

# High-Speed Electrochemical Particle Solver

Compute diffusion, filling and reaction overpotential inside electrode particles.

On 1,167 windows, our solver ran **17.90×** as fast as direct PyBaMM-based evaluation and **1.007×** as fast with response reuse.

## Where the time savings appear

| Particle workload | Median speed ratio against PyBaMM |
| --- | ---: |
| 40 constant-current configurations | **3.805×** |
| Selected 6C case at a 1 µV limit | **6.12×** |
| Selected current reversal at a 1 µV limit | **12.89×** |

The 40 configurations share five loads across two local releases, two output grids and two tolerances. We timed each configuration nine times. Reversal tests were separate.

## Model setup and reuse

![Twelve LG M50 windows with minute and one-second inputs. Build and run ratios were 5.46× and 5.22×. Existing host ratios were 1.011× and 1.024×. Reuse ratios were 1.004× and 0.992×.](P3-Particle-Solver.png)

| 12 LG M50 windows | Prepared 21-node PyBaMM | Our solver | Paired speed ratio |
| --- | ---: | ---: | ---: |
| New instance with minute inputs | 103.13 ms | 18.81 ms | **5.46×** |
| Existing host with minute inputs | 18.96 ms | 18.81 ms | 1.011× |
| Reused response with minute inputs | 4.62 ms | 4.57 ms | 1.004× |
| New instance with one-second inputs | 102.46 ms | 19.64 ms | **5.22×** |
| Existing host with one-second inputs | 20.17 ms | 19.64 ms | 1.024× |
| Reused response with one-second inputs | 5.49 ms | 5.54 ms | 0.992× |

Our solver finished first in all 21 paired rounds with a new instance for each input resolution. With a reused response, the two solvers performed similarly. PyBaMM was slightly faster on the one-second reuse test. Ratios are medians of paired measurements.

## Additional current histories

On **1,167 additional windows** from LG (1,024) and Samsung (143), setup was excluded. We compared direct and cached 21-node PyBaMM-based calculations separately. All 1,678 windows, including 511 earlier ones, passed the sampled numerical tests across five implementations.

A separate replay on 1,690 windows checked 33,800 minute endpoints. Preserving current order reduced discrepancies above 1 µV from **16,981 to 0**.

**Integration option.** Use the particle solver where a workflow rebuilds models or evaluates new load histories. Benchmark response reuse separately for an existing production model.

**Application**　Measure particle solver speed for a single run and for repeated calculations.

### Explore P3 integration options

[Siemens](../teams/siemens.md#p3) · [COMSOL](../teams/comsol.md#p3) · [Ionworks](../teams/ionworks.md#p3) · [PyBaMM](../teams/pybamm.md#p3) · [Cell & BMS](../teams/battery-teams.md#p3)

[Compare P3 evaluations](../compare.md#p3)　 ·　 [Integrated P3 + P4 engine](P3-P4-Integrated-Engine.md)

---

### P3 discussion

Does your workload build models repeatedly or reuse an existing response?

<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p3"><img src="../media/discuss.png" alt="Join discussion" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&amp;area=P3"><img src="../media/project.png" alt="Propose a project" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=suggestion.yml&amp;page=P3"><img src="../media/suggest.png" alt="Suggest an update" width="184"></a>

Everyone with access to this repository can read posts and replies. Use non-confidential examples. For sensitive details, [arrange a private discussion](../pilot.md#private-contact).

[All discussions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)　 ·　 [Project requests and suggestions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues)　 ·　 [Portfolio](../README.md)　 ·　 [View PDF](../Battery-Modeling-and-Diagnostics.pdf) · [Download PDF](https://github.com/invariant-research-lab/battery-modeling---diagnostics/raw/refs/heads/main/Battery-Modeling-and-Diagnostics.pdf)
