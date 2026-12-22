[Portfolio](../../README.md) · [P1 results](../../briefs/P1-Model-Accuracy.md) · [Compare evaluations](../../compare.md#p1) · [Private contact](../../pilot.md#private-contact)

# Can 101 samples miss a voltage peak?

**P1 · Simulated pulse and rest · 100 ms interval · 100 µV error limit**

A compact battery model reports a voltage every millisecond. All 101 readings are within tolerance. Would you accept the whole interval?

**[Download the interactive graph](https://github.com/invariant-research-lab/battery-modeling---diagnostics/raw/refs/heads/main/demos/Selected-Results.zip)** · Unzip and open `Battery-Explorer.html` in a browser. It works offline. You can also explore the case directly below.

## Inspect the 1 ms grid

The two readings closest to the peak are at 6 and 7 ms. The highest error across all 101 samples is **99.908 µV** at 7 ms.

![Detail of a 1 ms grid. The samples at 6 and 7 ms are both below the 100 µV limit.](grid.png)

<details>
<summary><strong>Reveal the P1 decision and inspect the peak</strong></summary>

**P1 flagged this interval.** A separate dense replay recorded **100.024 µV at 6.52 ms**. The error exceeds the limit by 0.024 µV. That changes the decision even though the two adjacent readings are both below the limit.

![The recorded curve crosses the 100 µV line between grid points. The dense maximum is 100.024 µV at 6.52 ms.](peak.png)

The interval audit supplies the decision. The replay shows where the peak was observed.

</details>

<details>
<summary>Compare the two endpoints</summary>

The larger endpoint error is **28.636 µV** at 100 ms.

![The two endpoints are below the limit, with a maximum of 28.636 µV.](ends.png)

</details>

<details>
<summary>Compare 13 nonuniform observations</summary>

The largest error in this schedule is **99.478 µV** at 7.6 ms.

![Thirteen observations of the same interval. The largest error is 99.478 µV.](thirteen.png)

</details>

[Request the extended evaluation](../../ACCESS.md) · [See the other examples](../../results/README.md)

## How often did this matter?

In the original simulated stress test, 689 of 1,600 intervals contained a breach. This is the one interval the 101-point schedule missed.

| Check | Breaches found | Missed |
| --- | ---: | ---: |
| Endpoints | 0 | 689 |
| 13 nonuniform samples | 686 | 3 |
| 101 uniform samples | 688 | 1 |
| **P1 interval audit** | **689** | **0** |

The error measures the absolute voltage difference between two numerical models. This example replays a recorded result. Switch between selected views of the recorded peak and the sampling schedules. The extended evaluation includes the numerical time series.

[Discuss the reporting interval](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p1) · [Propose a P1 test](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&area=P1)

Issues and discussions are visible to everyone with repository access. Use [private contact](../../pilot.md#private-contact) for restricted material.
