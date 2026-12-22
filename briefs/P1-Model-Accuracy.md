[Overview](../README.md)　 ·　 [By task](../briefs/README.md)　 ·　 [Compare](../compare.md)　 ·　 [Pilot & licensing](../pilot.md)　 ·　 [Forum](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)

# Battery Model Accuracy & Error Control

Detect voltage errors between reporting times and check whether a compact model stays within tolerance.

**689 of 689 hidden breaches** found in 1,600 simulated stress intervals. Checking the endpoints found none.

**[Explore the missed peak · Interactive P1 demo](../demos/p1/README.md)**

## Find peaks that sparse sampling misses

![Detected breaches out of 689. Endpoints found zero, 13 samples found 686, 101 samples found 688 and the audit found all 689.](P1-Model-Accuracy.png)

The interval audit detected **100% of the breaches in this series**. On eight stress profiles, the error limit was 100 µV. In one interval the 101-point check reached 99.908 µV, while dense replay reached 100.024 µV. That difference changed the decision.

| Separate check | Outcome |
| --- | --- |
| Revised compact model, same 1,600 intervals | Breaches fell from **689 to 0**. All intervals met the target against both numerical references. |
| 397 Samsung 50E profiles, first reference | **79,400 of 79,400** intervals within target |
| Same profiles, second reference | **79,400 of 79,400** intervals within target |

The Samsung checks reuse the same intervals. The voltage error measures the difference between mathematical models.

**Integration option.** Add a tolerance check to model reduction, solver validation or a BMS release workflow. The output flags intervals that need a closer look.

**Application**　Check whether voltage error can exceed a limit between reported samples.

### Explore P1 integration options

[Siemens](../teams/siemens.md#p1) · [COMSOL](../teams/comsol.md#p1) · [Ionworks](../teams/ionworks.md#p1) · [PyBaMM](../teams/pybamm.md#p1) · [Cell & BMS](../teams/battery-teams.md#p1)

[Compare P1 evaluations](../compare.md#p1)

---

### P1 discussion

Which error limit or reporting interval would change your decision about a compact model?

<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p1"><img src="../media/discuss.png" alt="Join discussion" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&amp;area=P1"><img src="../media/project.png" alt="Propose a project" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=suggestion.yml&amp;page=P1"><img src="../media/suggest.png" alt="Suggest an update" width="184"></a>

Everyone with access to this repository can read posts and replies. Use non-confidential examples. For sensitive details, [arrange a private discussion](../pilot.md#private-contact).

[All discussions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)　 ·　 [Project requests and suggestions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues)　 ·　 [Portfolio](../README.md)　 ·　 [View PDF](../Battery-Modeling-and-Diagnostics.pdf) · [Download PDF](https://github.com/invariant-research-lab/battery-modeling---diagnostics/raw/refs/heads/main/Battery-Modeling-and-Diagnostics.pdf)
