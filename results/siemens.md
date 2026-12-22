[Overview](../README.md)　 ·　 [By task](../briefs/README.md)　 ·　 [Compare](../compare.md)　 ·　 [Pilot & licensing](../pilot.md)　 ·　 [Forum](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)

**Results**　[PyBaMM](pybamm.md)　 ·　 [COMSOL](comsol.md)　 ·　 **Siemens**　 ·　 [Ionworks](ionworks.md)　 ·　 [Cell & BMS](../teams/battery-teams.md)　 ·　 [Charts & data](README.md)

# Siemens Simcenter Amesim · Load replay pilot

Our P4 component met the 0.05 µV limit across **53,032 sampled outputs** on eight Samsung 30T profiles. A first Amesim pilot would check the current actually applied between output times before comparing electrolyte voltage.

![On the Mixed1 step the two candidate inputs differ by 109.244 amperes per square metre at the midpoint.](../media/siemens-results.png)

[Current replay](#why-check-the-midpoint) · [Voltage sensitivity](#voltage-sensitivity) · [Timing](#local-results) · [First paired run](#first-paired-run)

## Why check the midpoint?

At 1,884.256 s on Mixed1, the prescribed current density is 160.498 A/m². A linear ramp between the same two logged endpoints would produce 51.254 A/m². Across the eight histories, the two representations would differ by more than 10⁻⁸ A/m² at **42,407 of 53,024 midpoints**. This is a local input test. We have no measured Amesim trajectory for these profiles.

## Voltage sensitivity

What happens to electrolyte voltage when a simulator connects the same current endpoints with straight ramps? We ran both input histories through the same local finite element model. The step and ramp currents match at the recorded endpoints. Their histories between those times change the salt distribution and the right-minus-left electrolyte potential.

**Mixed1 reached a 1.301 mV difference at 2,023.501 s.** The largest midpoint current difference occurred earlier, at 1,884.256 s. The peak voltage response and the peak current change can occur at different times.

| Selected profile | Midpoints with different currents | Peak midpoint gap, A/m² | Peak voltage gap, µV | Time of peak gap, s |
| --- | ---: | ---: | ---: | ---: |
| Mixed1 | 5,129 / 6,480 | 109.244 | 1,301.01 | 2,023.501 |
| Mixed5 | 4,049 / 5,331 | 112.466 | 1,313.87 | 1,971.497 |
| Mixed8 | 7,108 / 8,433 | 47.605 | 866.17 | 163.492 |

Across all eight profiles, the two voltage histories differed by more than 0.05 µV at **43,715 of 53,032 output times**. The classification at every time remained unchanged when we refined the mesh from 96 to 192 elements. A second integration of the same model reproduced the peaks on Mixed1 and Mixed5. This comparison measures input sensitivity. The solver error for a fixed input is reported separately below.

**Repeated timestamps.** Keeping the last current instead of the first at conflicting timestamps shifted the modeled potential by 2.700411 µV on Mixed2 and 2.106376 µV on Mixed6. We kept the first value in the eight reference schedules.

[Request the eight-profile timing table](../ACCESS.md) · [Local mesh check](comsol.md#electrolyte)

## Local results

| Eight-profile series | Invariant Research Lab | Amesim |
| --- | ---: | ---: |
| Output samples | 53,032 | Pending |
| Peak error against numerical reference | 0.000705 µV | Pending |
| Profiles within 0.05 µV | 8 / 8 | Pending |
| Median solve time | 17.79 ms | Pending |

Local standard and accelerated 900-cell baselines took 45.37 and 18.08 ms. The accelerated baseline’s peak error was 46.4 times the P4 peak. Times summarize eight profile medians, with nine measurements per profile. P4 had the lower median time on seven profiles. On Mixed7, FastFV900 took 15.8174 ms and P4 took 15.8262 ms.

The largest sampled P4 error occurred at the end of the hold following the largest current jump on seven profiles. Mixed8 peaked later, so the proposed check includes the full record.

## First paired run

Select [Mixed1 for P4](../compare.md#p4). Preserve 6,480 current holds. Log the initial value and 6,480 hold endpoints. Add 6,480 midpoints to check the applied input where available. Score the right-minus-left electrolyte potential on the original 6,481 output times. If only full-cell voltage is available, use a separate [P6 evaluation](../teams/siemens.md#p6).

**Evidence.** Invariant Research Lab, Siemens review R02, P4 integration pilot R01 and the additional local load sensitivity check. Model compatibility and paired timing remain open.

[Back to Siemens](../teams/siemens.md)　 ·　 [Pilot & licensing](../pilot.md)

---
### P4 discussion

Can your simulator report the actual current between successive output points?

<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p4"><img src="../media/discuss.png" alt="Join discussion" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&amp;area=P4"><img src="../media/project.png" alt="Propose a project" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=suggestion.yml&amp;page=Siemens%20results"><img src="../media/suggest.png" alt="Suggest an update" width="184"></a>

Everyone with access to this repository can read posts and replies. Use non-confidential examples. For sensitive details, [arrange a private discussion](../pilot.md#private-contact).

[All discussions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)　 ·　 [Project requests and suggestions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues)　 ·　 [Portfolio](../README.md)　 ·　 [View PDF](../Battery-Modeling-and-Diagnostics.pdf) · [Download PDF](https://github.com/invariant-research-lab/battery-modeling---diagnostics/raw/refs/heads/main/Battery-Modeling-and-Diagnostics.pdf)
