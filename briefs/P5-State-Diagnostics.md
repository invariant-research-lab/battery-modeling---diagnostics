[Overview](../README.md)　 ·　 [By task](../briefs/README.md)　 ·　 [Compare](../compare.md)　 ·　 [Pilot & licensing](../pilot.md)　 ·　 [Forum](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)

# Battery State Identification & Diagnostics

Identify particle states from short voltage records and choose follow-up measurements for ambiguous cases.

**141 of 141** new ambiguous pairs separated on repeat, up from 34 in the earlier protocol under varying backgrounds.

## Resolve more records with the same readings

On 240 simulated records with 36 observations each, the earlier screen resolved 63. Our first version resolved 184 and the refined check resolved **193**. That is **130 additional decisions** and **3.06 times** the earlier count. The other 47 cases remained ambiguous.

![Records meeting filling and relaxation-rate targets at 36, 40, 48 and 69 readings. Initial set 193, 213, 230 and 238 of 240. New set 286, 318, 350 and 359 of 360.](P5-State-Diagnostics.png)

| Readings per record | Initial set of 240 | New set of 360 |
| ---: | ---: | ---: |
| 36 | 193 | 286 |
| 40 | 213 | 318 |
| 48 | 230 | 350 |
| 69 | **238** | **359** |

## Shorten a follow-up test

In a separate study, 38 of 180 simulated records supported conflicting fits after 24 observations. The original follow-up resolved **3 of 38** with 12 extra readings over 140 seconds. A redesigned 12-reading test resolved **38 of 38** in the same time. Four additional readings over **14 seconds** matched that result when measurement continued without a break.

## Repeat a test under a changing voltage background

The earlier and revised protocols each used 69 readings over 329 seconds per record. In the new set, 19 of 160 pairs separated initially. The revised repeat test separated **4.15 times** as many of the remaining pairs as the earlier protocol.

| Pairs tested | Earlier | Revised |
| --- | ---: | ---: |
| Prior set, including case 60 | 16 / 62 | **62 / 62** |
| Retained pairs from the initial records | 0 / 2 | 2 / 2 |
| Retained pair from the new records | 0 / 1 | 1 / 1 |
| Constructed controls | 0 / 3 | 3 / 3 |
| New ambiguous pairs | 34 / 141 | **141 / 141** |

## Filling estimates and record checks

The following interval result covers **particle filling alone** in a simulation with bounded background drift and independent timing evidence.

| Check | Result |
| --- | --- |
| Separation margin | **337 of 337** positive, including 128 boundary cases. Minimum margin of 0.502244 µV per reading |
| Held-out filling values | **1,024 of 1,024** inside the estimated intervals. Widest interval of 0.001705 against a 0.002 limit |
| Timing and recovery | **437 to 0** hidden voltage violations across 1,288 trials after recovery from intact raw records |
| Screening | **1,880 of 1,880** expected decisions. 1,280 filling intervals, 184 records routed to the earlier evaluation and 416 sent for review |

**Integration option.** Help BMS, diagnostics and reconditioning teams choose when to accept an estimate, extend a test or request a new record. The figures describe simulated states.

**Application**　Decide when another measurement can distinguish competing states.

### Explore P5 integration options

[Siemens](../teams/siemens.md#p5) · [COMSOL](../teams/comsol.md#p5) · [Ionworks](../teams/ionworks.md#p5) · [PyBaMM](../teams/pybamm.md#p5) · [Cell & BMS](../teams/battery-teams.md#p5)

[Compare P5 evaluations](../compare.md#p5)

---

### P5 discussion

What is the shortest follow-up test that would still support your decision?

<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p5"><img src="../media/discuss.png" alt="Join discussion" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&amp;area=P5"><img src="../media/project.png" alt="Propose a project" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=suggestion.yml&amp;page=P5"><img src="../media/suggest.png" alt="Suggest an update" width="184"></a>

Everyone with access to this repository can read posts and replies. Use non-confidential examples. For sensitive details, [arrange a private discussion](../pilot.md#private-contact).

[All discussions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)　 ·　 [Project requests and suggestions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues)　 ·　 [Portfolio](../README.md)　 ·　 [View PDF](../Battery-Modeling-and-Diagnostics.pdf) · [Download PDF](https://github.com/invariant-research-lab/battery-modeling---diagnostics/raw/refs/heads/main/Battery-Modeling-and-Diagnostics.pdf)
