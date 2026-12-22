[Overview](../README.md)　 ·　 [By task](../briefs/README.md)　 ·　 [Compare](../compare.md)　 ·　 [Pilot & licensing](../pilot.md)　 ·　 [Forum](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)

**Results**　[PyBaMM](pybamm.md)　 ·　 [COMSOL](comsol.md)　 ·　 [Siemens](siemens.md)　 ·　 **Ionworks**　 ·　 [Cell & BMS](../teams/battery-teams.md)　 ·　 [Charts & data](README.md)

# Ionworks · Which readings resolve an uncertain state?

In 360 new simulations, **12 scheduled rest readings resolved 64 additional records**. The test asks whether the initial filling of a particle and its relaxation rate can both be determined within agreed bounds.

![The 36, 40, 48 and 69 reading plans reached both targets in 286, 318, 350 and 359 of 360 simulations.](../media/ionworks-results.png)

[Measurement plans](#p5--select-a-measurement-plan) · [Case 38](#case-38) · [Particle solver](#p3--repeat-particle-simulations)

## P5 · Select a measurement plan

| Readings | Development set | New simulations | Unresolved in the new set |
| ---: | ---: | ---: | ---: |
| 36 | 193 / 240 | 286 / 360 | 74 |
| 40 | 213 / 240 | 318 / 360 | 42 |
| 48 | 230 / 240 | 350 / 360 | 10 |
| 69 | 238 / 240 | 359 / 360 | 1 |

The 69-reading plan resolved nine more cases than the 48-reading plan. One new record still admitted conflicting states. Each reading allowed ±2 µV. Full interval widths had to stay within 0.002 for filling and 0.020 s⁻¹ for relaxation rate. We carried forward successes at 36 readings and assessed each larger plan on the remaining cases. The added observations occur during the original windows and require advance scheduling.

**Separate repeat test.** With a varying voltage background, 141 of 160 candidate pairs were ambiguous after the initial screen. The previous repeat protocol distinguished 34 of these 141 pairs. A redesigned current profile distinguished all 141 under the tested background bounds. The smallest remaining margin was 0.561 µV per candidate. In a separate check, all 1,024 held-out simulated filling values fell inside their intervals. The result requires an independent time record.

## Case 38

The 69-reading plan resolved **359 of 360 new records (99.72%)**. In case 38, two candidates compatible with the original observations still differed by 0.002106 in initial filling, above the 0.002 target. We kept that record unresolved.

A separate simulation asked whether the same two candidates could produce a common observation under a second load. The previous repeat left them overlapping. The revised load produced a projected gap of **7.239 µV**, above the combined allowance of 5.80 µV. The margin was 0.719 µV per candidate. We also checked the two unresolved development cases.

| Series | Case | Original plan | Previous repeat | Revised gap, µV | Margin per candidate, µV |
| --- | ---: | --- | --- | ---: | ---: |
| New | 38 | Ambiguous | Overlap | 7.239 | 0.719 |

All three specified pairs separated, including two earlier development cases. The table shows the new case. The repeat test allowed a changing background and 2.90 µV per candidate. Its decision applies to each tested pair. The original two-parameter recovery count remains 359 of 360. These three follow-ups sit outside the 141-pair study.

[Request measurement plans and repeat cases](../ACCESS.md)

## P3 · Repeat particle simulations

Across 40 constant-current cases, the median speed ratio was 3.805× against PyBaMM. Two selected tests at the 1 µV limit reached 6.12× at 6C and 12.89× during current reversal. Both sides met the limits in all 42 cases. [Inspect the direct PyBaMM comparisons](pybamm.md).

## Proposed Ionworks evaluation

For [P5](../teams/ionworks.md#p5), compare the same records, state definitions, error bounds and decision rules. For [P3](../teams/ionworks.md#p3), agree on outputs, initial conditions and reuse policy before comparing times. Each component can be evaluated separately. Matched Ionworks runs remain open.

**Evidence.** Invariant Research Lab, P5 Identifiability R01, P5 Robust R03 (review R03.3) and the S13 1.4.0-eval benchmark. The diagnostic results describe simulated states.

[Back to Ionworks](../teams/ionworks.md)　 ·　 [Pilot & licensing](../pilot.md)

---
### P5 discussion

What uncertainty would justify scheduling additional voltage readings?

<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p5"><img src="../media/discuss.png" alt="Join discussion" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&amp;area=P5"><img src="../media/project.png" alt="Propose a project" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=suggestion.yml&amp;page=Ionworks%20results"><img src="../media/suggest.png" alt="Suggest an update" width="184"></a>

Everyone with access to this repository can read posts and replies. Use non-confidential examples. For sensitive details, [arrange a private discussion](../pilot.md#private-contact).

[All discussions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)　 ·　 [Project requests and suggestions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues)　 ·　 [Portfolio](../README.md)　 ·　 [View PDF](../Battery-Modeling-and-Diagnostics.pdf) · [Download PDF](https://github.com/invariant-research-lab/battery-modeling---diagnostics/raw/refs/heads/main/Battery-Modeling-and-Diagnostics.pdf)
