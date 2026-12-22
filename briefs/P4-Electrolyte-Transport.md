[Overview](../README.md)　 ·　 [By task](../briefs/README.md)　 ·　 [Compare](../compare.md)　 ·　 [Pilot & licensing](../pilot.md)　 ·　 [Forum](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)

# Accelerated Electrolyte Transport Solver

Calculate ion transport, boundary concentrations and the electrolyte contribution to voltage.

Our solver ran **2.54×** as fast as a standard grid. The accelerated grid’s peak error was **46.4 times** ours on eight additional profiles.

## Accuracy and runtime on eight Samsung 30T profiles

![Prepared median times on eight additional profiles. Standard grid 45.37 ms, accelerated grid 18.08 ms, our solver 17.79 ms.](P4-Electrolyte-Transport.png)

| Workload | Local grid | Our solver | Median paired ratio |
| --- | ---: | ---: | ---: |
| Standard 900-cell grid, ready | 45.37 ms | 17.79 ms | **2.54×** |
| Accelerated 900-cell grid, ready | 18.08 ms | 17.79 ms | 1.02× |
| First use including grid assembly | 55.52 ms | 18.24 ms | **3.04×** |

Our layered electrolyte calculation had the lowest sampled peak error on **8 of 8** profiles. Each 900-cell grid reached 0.032726 µV at the displayed precision. Our peak was **0.000705 µV**. All three met the 0.05 µV limit. Timing ratios use paired profile results.

## Simcenter Amesim comparison

**Local side complete. Siemens run outstanding.** These are the same eight profiles as above. The test compares the electrolyte potential difference across three layers under an identical prescribed load.

| Numerical check | Our P4 result | Simcenter Amesim |
| --- | ---: | ---: |
| Samsung 30T load profiles at 25 °C | 8 | — |
| Matched output samples | 53,032 | — |
| Sampled error limit | 0.05 µV | — |
| Largest sampled error | 0.000705 µV | — |
| Limit divided by peak error | **70.9×** | — |
| Profiles within target | **8 of 8** | — |

The 70.9× factor measures headroom against the numerical limit. The 46.4× factor above compares local grid errors. **No Siemens accuracy or speed ratio is available.**

[Simcenter Amesim’s electrochemical example](https://blogs.sw.siemens.com/simcenter/discover-battery-electrochemical-modeling-in-simcenter-amesim/) uses a coupled cell model. A valid P4 comparison requires matching the isolated transport problem and exporting the potential difference between the electrolyte boundaries. A terminal voltage trace answers a separate cell-level question.

### A first test with Battery Cycler

[Siemens Battery Cycler](https://blogs.sw.siemens.com/simcenter/simcenter-amesim-battery-cycler/) accepts external current profiles. We propose using Mixed1 first. Check current units, sign, step timing and the applied signal before comparing voltage. The 6,481 output samples include the initial value.

[Open the Siemens evaluation](../teams/siemens.md#p4) · [Open the COMSOL evaluation](../teams/comsol.md#p4) · [Compare the two plans](../compare.md#p4)

## Additional loads for Siemens and COMSOL evaluations

| Local check | Uniform electrolyte | Layered electrolyte |
| --- | ---: | ---: |
| Sampled checks on 397 Samsung 50E profiles and 2,044 LG M50T segments | **2,441 / 2,441** | **2,441 / 2,441** |
| Reporting times on 122 continuous profiles | 1,072,650 | 1,072,650 |
| Differences above 1 µV with grouped inputs | 202,896 | 149,886 |
| Differences above 1 µV with ordered inputs | **0** | **0** |

The continuous set comprises 63 Samsung 30T and 59 LG HG2 records. Both models used the same reporting times. These results compare computed electrolyte contributions under recorded currents.

**Integration option.** Evaluate transport as a standalone component or combine it with P3 in the P6 engine. A direct platform check needs the same model, loads, outputs and numerical reference. Timing requires matched runs on the same hardware.

**Application**　Evaluate electrolyte voltage under changing current loads.

### Explore P4 integration options

[Siemens](../teams/siemens.md#p4) · [COMSOL](../teams/comsol.md#p4) · [Ionworks](../teams/ionworks.md#p4) · [PyBaMM](../teams/pybamm.md#p4) · [Cell & BMS](../teams/battery-teams.md#p4)

[Compare P4 evaluations](../compare.md#p4)　 ·　 [Integrated P3 + P4 engine](P3-P4-Integrated-Engine.md)

---

### P4 discussion

Can your model export the electrolyte potential difference at the requested times?

<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md#p4"><img src="../media/discuss.png" alt="Join discussion" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml&amp;area=P4"><img src="../media/project.png" alt="Propose a project" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=suggestion.yml&amp;page=P4"><img src="../media/suggest.png" alt="Suggest an update" width="184"></a>

Everyone with access to this repository can read posts and replies. Use non-confidential examples. For sensitive details, [arrange a private discussion](../pilot.md#private-contact).

[All discussions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)　 ·　 [Project requests and suggestions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues)　 ·　 [Portfolio](../README.md)　 ·　 [View PDF](../Battery-Modeling-and-Diagnostics.pdf) · [Download PDF](https://github.com/invariant-research-lab/battery-modeling---diagnostics/raw/refs/heads/main/Battery-Modeling-and-Diagnostics.pdf)
