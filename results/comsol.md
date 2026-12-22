[Overview](../README.md)　 ·　 [By task](../briefs/README.md)　 ·　 [Compare](../compare.md)　 ·　 [Pilot & licensing](../pilot.md)　 ·　 [Forum](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)

**Results**　[PyBaMM](pybamm.md)　 ·　 **COMSOL**　 ·　 [Siemens](siemens.md)　 ·　 [Ionworks](ionworks.md)　 ·　 [Cell & BMS](../teams/battery-teams.md)　 ·　 [Charts & data](README.md)

# COMSOL records · What survives a shorter report?

On the archived 3C discharge, selecting 101 of 200 voltage readings after the run reduced peak reconstruction error from **7,589.59 to 30.47 µV**. Both reports used exactly the same number of readings. The **249.1×** factor measures the reduction in reporting error on this trace.

[Reporting](#reporting)　 ·　 [Electrolyte](#electrolyte)　 ·　 [Coupled cell](#coupled-cell)　 ·　 [Paired evaluation](#paired-evaluation)

## Reporting

![Five discharge rates on a logarithmic error scale. All five offline selections stay below 100 microvolts. All five alternating selections exceed it.](../media/comsol-results.png)

A report that retains every other sample and both endpoints missed the 100 µV target at **77 of 495 omitted points**. Shifting that grid by one index gave 74 misses. The P1 check flagged every observed breach in both reports using the original curves. A peak that the original file never recorded remains unknown.

| Selected discharge | Alternating, µV | Shifted, µV | Selected offline, µV | Minimum readings for 100 µV | Streaming readings | Streaming peak, µV |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0.1C | 2,691.38 | 2,167.63 | 8.18 | 54 | 54 | 98.52 |
| 1C | 5,040.05 | 3,402.13 | 26.00 | 61 | 61 | 99.26 |
| 3C | 7,589.59 | 7,090.19 | 30.47 | 70 | 70 | 98.35 |

Alternating, shifted and offline reports each use 101 readings. We measured the peak error at the original times after linear reconstruction. The streaming columns use a separate sample count. Minimum counts apply to these records with both endpoints retained.

**Can one schedule serve another load?** A 101-point schedule selected on four curves exceeded the limit on the fifth at 0.1C, 0.5C and 3C. The five tests produced 16 violations in total. The 1C and 2C tests stayed within the limit. Use a separate validation trace before adopting a fixed schedule.

**Streaming option.** The experimental adapter processed each incoming reading and retained **310 out of 1,000** across the five discharges. That is a 69% reduction in sample count. Every sampled error stayed below 100 µV after rounding saved voltages to six decimals in volts. The adapter needs one subsequent reading before deciding whether to save the previous one. All 120 synthetic signals in 60 phase pairs met the error target, but 65 needed more than 101 readings. The separate 1+1D record used 105 of 600 readings and peaked at 98.88 µV.

[Request all six reporting checks](../ACCESS.md) · [Explore P1](../briefs/P1-Model-Accuracy.md)　 ·　 [Try the separate peak replay](../demos/p1/README.md)

## Electrolyte

Eight Samsung 30T load histories drove the same local three-layer problem at **53,032 output times**. A separate local finite element implementation checked the electrolyte boundary voltage against the same numerical reference as P4.

| Maximum sampled difference | µV |
| --- | ---: |
| P4 versus reference | 0.00070489 |
| Finest finite element result versus reference | 0.00000440 |
| Finest finite element result versus P4 | 0.00070852 |

At 12 elements the finite element peak was 0.3080 µV, above the 0.05 µV limit. It fell to 0.01877 µV at 24 elements and decreased on every profile through 48, 96 and 192 elements. All eight profiles met the limit at the finest level.

The public 1D cell has 100 / 25 / 100 µm layers. The local P4 problem has 42 / 36 / 42 µm layers and prescribed reactions. Its finite element results come from the lab. [Request mesh refinement](../ACCESS.md) · [Current replay](siemens.md#voltage-sensitivity) · [Compare P4 across teams](../compare.md#p4)

## Coupled cell

The local P6 replay reproduced all four saved voltage series at 8,000 points across the original 40 windows. Eight additional synthetic windows form four phase pairs. Peaks below are absolute terminal voltage differences from the refined local reference.

| Windows | Fast peak, µV | Fast within 100 µV | Fine peak, µV | Fine within 1 µV |
| --- | ---: | ---: | ---: | ---: |
| Initial | 73.9824 | 20 / 20 | 0.0934 | 20 / 20 |
| Additional | 63.6396 | 14 / 14 | 0.0917 | 14 / 14 |
| Recovered | 59.1869 | 2 / 2 | 0.0944 | 2 / 2 |
| Stress | 101.3606 | 3 / 4 | 0.1736 | 4 / 4 |
| New phase tests | 100.4153 | 6 / 8 | 0.1678 | 8 / 8 |

**Why the last reading is insufficient.** Fast exceeded its limit at 46 readings under constant high load and seven readings in each of two ripple cases. Both ripple cases finished within the limit. All 60 breach locations persisted as the reference step was reduced from 50 to 25 and 12.5 ms.

Changing only the order of the 200 current values in one diagnostic run produced 28 breaches in ascending order and zero in descending order. Fine met its limit in all 48 windows and all ten separate diagnostic runs, including a repeat. These results concern terminal voltage. [Request the ten-run table](../ACCESS.md) · [Review the integrated engine](../briefs/P3-P4-Integrated-Engine.md)

| Order of the same 200 values | Fast peak, µV | Readings over 100 µV | Fine peak, µV |
| --- | ---: | ---: | ---: |
| Original | 100.400 | 7 | 0.1045 |
| Ascending | 100.963 | 28 | 0.1039 |
| Descending | 98.943 | 0 | 0.1068 |

The mean and range stayed fixed. All three profiles started from the same state. The original sequence ended at 99.454 µV in Fast mode, concealing the seven earlier breaches.

## Paired evaluation

| Workload | What the partner supplies | Status |
| --- | --- | --- |
| [P1 · Reporting](../teams/comsol.md#p1) | Compact and dense outputs over the same intervals | Archived reporting complete. Matched host run pending |
| [P4 · Mixed1](../teams/comsol.md#p4) | Applied current and right-minus-left electrolyte potential at 6,481 points | Native COMSOL run pending |
| [P6 · HWFET](../teams/comsol.md#p6) | Matched cell, starting state and terminal voltage at 200 times over 20 s | Native COMSOL run pending |

For a speed comparison, agree on accuracy, outputs and hardware first. [Model Builder](https://www.comsol.com/comsol-multiphysics/model-builder) supports numerical CSV export. Use the private contact channel for input files.

**Sources.** Invariant Research Lab, COMSOL checks R02. The six archived COMSOL records are distributed by the [PyBaMM team, v1.0.2](https://github.com/pybamm-team/pybamm-data/releases/tag/v1.0.2). The [1D example](https://docs.pybamm.org/en/stable/source/examples/notebooks/models/compare-comsol-discharge-curve.html) documents the five discharge rates.

[Back to COMSOL](../teams/comsol.md)　 ·　 [Pilot & licensing](../pilot.md)

---
### P1 discussion

Which reporting budget and error limit would make this check useful for your model?

<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p1"><img src="../media/discuss.png" alt="Join discussion" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&amp;area=P1"><img src="../media/project.png" alt="Propose a project" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=suggestion.yml&amp;page=COMSOL%20results"><img src="../media/suggest.png" alt="Suggest an update" width="184"></a>

Everyone with access to this repository can read posts and replies. Use non-confidential examples. For sensitive details, [arrange a private discussion](../pilot.md#private-contact).

[All discussions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)　 ·　 [Project requests and suggestions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues)　 ·　 [Portfolio](../README.md)　 ·　 [View PDF](../Battery-Modeling-and-Diagnostics.pdf) · [Download PDF](https://github.com/invariant-research-lab/battery-modeling---diagnostics/raw/refs/heads/main/Battery-Modeling-and-Diagnostics.pdf)
