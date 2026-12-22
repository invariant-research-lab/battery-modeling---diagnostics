[Overview](../README.md)　 ·　 [By task](../briefs/README.md)　 ·　 [Compare](../compare.md)　 ·　 [Pilot & licensing](../pilot.md)　 ·　 [Forum](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)

**Results**　**PyBaMM**　 ·　 [COMSOL](comsol.md)　 ·　 [Siemens](siemens.md)　 ·　 [Ionworks](ionworks.md)　 ·　 [Cell & BMS](../teams/battery-teams.md)　 ·　 [Charts & data](README.md)

# PyBaMM · Matched solver comparisons

Our particle solver returned smaller peak errors on **all three outputs in all 42 configurations**. Both implementations met their agreed limits. The median speed ratio was **3.805×** for the 40 constant-current configurations. Two reversal tests were scored separately.

[Release checks](#release-checks)　 ·　 [Timing](#timing)　 ·　 [Repeated calculations](#repeated-calculations)　 ·　 [Request the 42-case table](../ACCESS.md)

## Release checks

We matched 186,264 output points per implementation against the same numerical reference. Tests covered surface filling, volume-average filling and reaction overpotential of one spherical particle. The overpotential limits split the cases into two groups.

| Limit | Cases | PyBaMM peak | Lab peak | Ratio of group peaks |
| --- | ---: | ---: | ---: | ---: |
| 1 µV | 21 | 0.966962 µV | 0.008851 µV | 109.25× |
| 5 µV | 21 | 4.985194 µV | 0.008851 µV | 563.26× |

These ratios compare unrounded group maxima for overpotential. Each group peaked on a current reversal. The absolute limits for surface and volume-average filling were 0.001 and 0.0000001 respectively.

**Release control.** The P2 checker classified 933 of 933 offline controls as expected, covering 169 valid results, 254 numerical failures and 510 invalid inputs. A separate set of 764 controls also agreed with expected decisions.

**Sampling matters.** A separate PyBaMM uniform-grid control at 4C with 15,360 cells gave 0.993066 µV on 3,605 times and 1.123853 µV on 5,652 times. The denser grid exposed a breach of the 1 µV limit. Neither control contributes to the speed ratio.

## Timing

| Selected 1 µV cases | Times | PyBaMM | Lab solver | Speed ratio |
| --- | ---: | ---: | ---: | ---: |
| C19 · 6C discharge | 5,652 | 23.800 ms | 3.887 ms | 6.12× |
| R41 · −10C to +10C | 562 | 8.067 ms | 0.626 ms | 12.89× |

The 40 constant-current cases combine five rates, two output grids, two limits and PyBaMM versions 26.12.0.0 and 26.11.0.1. The two examples above used 26.12.0.0. Each ratio divides the median PyBaMM time by the median lab time over nine measured runs per side. The two values at 0.25 s preserve both sides of the reversal. Model setup and file access were outside these particle timings.

Across the 40 constant-current configurations, the time ratios ranged from 1.37× to 16.58×. The largest ratio came from C29 at 6C with 3,605 output times, a 1 µV limit and PyBaMM 26.11.0.1. The 3.805× median gives each configuration equal weight.

The full evaluation uses the saved decimal output values for both implementations. We checked all 186,264 rows on each side, preserving the two segment values at the reversal. The rows cover individual configurations, some of which share a time grid.

## Repeated calculations

![At one-second input resolution for 12 LG windows, building and running took 19.64 versus 102.46 ms. Reusing the response took 5.54 versus 5.49 ms.](../media/pybamm-results.png)

The LG M50 batch tests compare 12 windows with a prepared 21-node PyBaMM implementation. The entries are medians of 21 paired time ratios. Values above one favor our component.

| Timing boundary | Minute inputs | One-second inputs |
| --- | ---: | ---: |
| Build and run | 5.461× | 5.216× |
| Run inside an existing host | 1.011× | 1.024× |
| Reuse the prepared response | 1.004× | 0.992× |

With one-second input and response reuse, PyBaMM was slightly faster. The largest gain occurred when each batch required fresh setup.

| Separate window benchmarks | Direct PyBaMM evaluation | Reuse of the PyBaMM response |
| --- | ---: | ---: |
| 1,167 additional LG and Samsung windows | 17.902× | 1.007× |
| 1,690 recorded windows at one-second resolution | 15.329× | 1.003× |

The studies overlap and are reported separately. On the 1,690 recorded inputs, all tested one-second routes met the numerical limits. On a separate set of 160 synthetic loads, the 21-node direct and prepared controls both exceeded the terminal voltage limit on the same 27 cases. Our route and the prepared 25-node control passed all 160.

[Request setup, reuse and window timings](../ACCESS.md)

**Integration options.** Use [P2](../briefs/P2-Solver-Verification.md) as a release check for matched outputs, or evaluate [P3](../briefs/P3-Particle-Solver.md) on a repeated workload with the same preparation and reuse policy as the target application.

**Evidence.** Invariant Research Lab, S13 1.4.0-eval, P2 release review, integration pilot and P3 workload checks. These are local developer benchmarks on specific problems. The [extended evaluation](../ACCESS.md) keeps the version, workload, limits, numerical peaks and time ratio together.

[Back to PyBaMM](../teams/pybamm.md)　 ·　 [Pilot & licensing](../pilot.md)

---
### P2 discussion

Which release, output grid or timing boundary should we test next?

<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p2"><img src="../media/discuss.png" alt="Join discussion" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&amp;area=P2"><img src="../media/project.png" alt="Propose a project" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=suggestion.yml&amp;page=PyBaMM%20results"><img src="../media/suggest.png" alt="Suggest an update" width="184"></a>

Everyone with access to this repository can read posts and replies. Use non-confidential examples. For sensitive details, [arrange a private discussion](../pilot.md#private-contact).

[All discussions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)　 ·　 [Project requests and suggestions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues)　 ·　 [Portfolio](../README.md)　 ·　 [View PDF](../Battery-Modeling-and-Diagnostics.pdf) · [Download PDF](https://github.com/invariant-research-lab/battery-modeling---diagnostics/raw/refs/heads/main/Battery-Modeling-and-Diagnostics.pdf)
