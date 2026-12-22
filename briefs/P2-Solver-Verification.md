[Overview](../README.md)　 ·　 [By task](../briefs/README.md)　 ·　 [Compare](../compare.md)　 ·　 [Pilot & licensing](../pilot.md)　 ·　 [Forum](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)

# Battery Solver Verification & Benchmarking

Test solver releases against reference outputs and distinguish numerical failures from invalid data.

The archived PyBaMM peak overpotential error was **563.26 times ours** in the 5 µV group. Both solvers met the limit.

## Verify accuracy on three outputs

Our solver had lower peak errors in **42 of 42 configurations** for surface filling, average filling and reaction overpotential. Each side supplied 186,264 matched points, including samples around current reversal.

![Peak overpotential errors at 1 and 5 µV limits. The archived PyBaMM group peaks were 0.966962 and 4.985194 µV. Our peak was 0.008851 µV in both groups. Ratios were 109.25× and 563.26×.](P2-Solver-Verification.png)

Each group contains 21 configurations. The factors compare group maxima using unrounded errors. They describe overpotential accuracy on these runs.

## Release and history checks

| Test | Result |
| --- | --- |
| Offline control cases | **933 of 933** classifications correct across 169 valid records, 254 numerical failures and 510 invalid inputs |
| 254 Samsung pulse records | Differences above 1 µV fell from **508 to 0** over 279,400 endpoints when we preserved current order |
| Runtime for those endpoint calculations | **1.39×** the speed of a prepared full-grid FFT in this workload |
| Additional Samsung and LG loads | **2,441 of 2,441** sampled checks passed on the same segments used for P4 |

**Integration option.** Run the verification package before a solver release and compare the results across versions. A failed numerical result and an unusable export receive separate decisions.

**Application**　Compare solver releases using matched outputs and error limits.

### Explore P2 integration options

[Siemens](../teams/siemens.md#p2) · [COMSOL](../teams/comsol.md#p2) · [Ionworks](../teams/ionworks.md#p2) · [PyBaMM](../teams/pybamm.md#p2) · [Cell & BMS](../teams/battery-teams.md#p2)

[Compare P2 evaluations](../compare.md#p2)

---

### P2 discussion

Which output or failure should the next release check cover?

<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p2"><img src="../media/discuss.png" alt="Join discussion" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&amp;area=P2"><img src="../media/project.png" alt="Propose a project" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=suggestion.yml&amp;page=P2"><img src="../media/suggest.png" alt="Suggest an update" width="184"></a>

Everyone with access to this repository can read posts and replies. Use non-confidential examples. For sensitive details, [arrange a private discussion](../pilot.md#private-contact).

[All discussions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)　 ·　 [Project requests and suggestions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues)　 ·　 [Portfolio](../README.md)　 ·　 [View PDF](../Battery-Modeling-and-Diagnostics.pdf) · [Download PDF](https://github.com/invariant-research-lab/battery-modeling---diagnostics/raw/refs/heads/main/Battery-Modeling-and-Diagnostics.pdf)
