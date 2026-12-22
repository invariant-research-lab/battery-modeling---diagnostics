![Invariant Research Lab. Advanced Battery Computational Technologies. Five standalone technologies and one integrated engine.](briefs/Portfolio.png)

**[View presentation](Battery-Modeling-and-Diagnostics.pdf)** · [Download PDF](https://github.com/invariant-research-lab/battery-modeling---diagnostics/raw/refs/heads/main/Battery-Modeling-and-Diagnostics.pdf)　 ·　 [Compare evaluations](compare.md)　 ·　 [Pilot & licensing](pilot.md)　 ·　 [Evaluation license](LICENSE.md)　 ·　 [Partner forum](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)

**[Interactive demo · Can 101 samples miss a voltage peak?](demos/p1/README.md)**　 ·　 [20 applications](applications.md)　 ·　 [Full technical evaluation](#full-technical-evaluation)

## Have an unresolved battery challenge?

<table>
<tr><td>
<p>Does a simulation miss a voltage peak, run too slowly or disagree with a measurement? Tell us what you expected and what happened. We welcome problems beyond P1–P6.</p>
<p><a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=battery-challenge.yml"><img src="media/submit-challenge.svg" width="211" alt="Submit a Challenge"></a>　<a href="pilot.md#private-contact"><img src="media/private-discussion.svg" width="211" alt="Private Discussion"></a></p>
<p><strong>Your challenge may become our next research project.</strong><br>
Everyone with repository access can read submitted issues. For sensitive details, use Private Discussion.</p>
</td></tr>
</table>

## Results by platform

**[Explore selected charts and benchmarks](results/README.md)**　 ·　 [Download the offline explorer](https://github.com/invariant-research-lab/battery-modeling---diagnostics/raw/refs/heads/main/demos/Selected-Results.zip)

| Review | What the test showed | Evidence |
| --- | --- | --- |
| **[PyBaMM](results/pybamm.md)** | The particle solver was 3.805× faster at the median across 40 constant-current cases. Both solvers met the limits in all 42 tests. | Direct local benchmarks |
| **[COMSOL · R02](results/comsol.md)** | At 3C, selecting 101 readings offline instead of alternating samples reduced peak reporting error from 7,589.59 to 30.47 µV. | Archived curves and separate local P4 and P6 checks |
| **[Siemens Simcenter](results/siemens.md)** | Replaying the same current endpoints as ramps instead of steps changed the modeled electrolyte voltage by up to [1.314 mV](results/siemens.md#voltage-sensitivity). | Local load replay study |
| **[Ionworks](results/ionworks.md)** | The 69-reading plan resolved 359 of 360 simulations. A separate [repeat test](results/ionworks.md#case-38) distinguished the two candidates in case 38. | Local diagnostic study |

[Selected PyBaMM cases](results/pybamm.md#timing)　 ·　 [COMSOL paired evaluation](results/comsol.md#paired-evaluation)　 ·　 [Cell and BMS diagnostics](teams/battery-teams.md)

## Choose an engineering task

Select the problem you want to solve. Each link opens an evaluation plan with related technologies and supporting results.

| Engineering task | First evaluation | Technologies |
| --- | --- | --- |
| **[Dynamic load replay](teams/siemens.md)** | [P4 · Replay a dynamic load](teams/siemens.md#can-a-dynamic-load-be-replayed-faithfully) | [P1](briefs/P1-Model-Accuracy.md) · [P3](briefs/P3-Particle-Solver.md) · [P4](briefs/P4-Electrolyte-Transport.md) · [P5](briefs/P5-State-Diagnostics.md) · [P6](briefs/P3-P4-Integrated-Engine.md) |
| **[Voltage sampling and reporting](teams/comsol.md)** | [P1 · Check hidden voltage peaks](teams/comsol.md#can-sparse-reports-hide-an-error) | [P1](briefs/P1-Model-Accuracy.md) · [P2](briefs/P2-Solver-Verification.md) · [P3](briefs/P3-Particle-Solver.md) · [P4](briefs/P4-Electrolyte-Transport.md) · [P6](briefs/P3-P4-Integrated-Engine.md) |
| **[State identification and solver reuse](teams/ionworks.md)** | [P5 & P3 · Repeat tests and solver setup](teams/ionworks.md#which-observation-would-resolve-an-ambiguous-state) | [P1](briefs/P1-Model-Accuracy.md) · [P2](briefs/P2-Solver-Verification.md) · [P3](briefs/P3-Particle-Solver.md) · [P4](briefs/P4-Electrolyte-Transport.md) · [P5](briefs/P5-State-Diagnostics.md) · [P6](briefs/P3-P4-Integrated-Engine.md) |
| **[Solver verification and speed](teams/pybamm.md)** | [P2 & P3 · Review direct comparisons](teams/pybamm.md#review-archived-solver-comparisons) | [P2](briefs/P2-Solver-Verification.md) · [P3](briefs/P3-Particle-Solver.md) · [P4](briefs/P4-Electrolyte-Transport.md) · [P6](briefs/P3-P4-Integrated-Engine.md) |
| **[Battery diagnostics and retesting](teams/battery-teams.md)** | [P1 & P5 · Test duration and BMS accuracy](teams/battery-teams.md#when-is-a-second-test-worth-running) | [P1](briefs/P1-Model-Accuracy.md) · [P5](briefs/P5-State-Diagnostics.md) |

**[Siemens and COMSOL side by side](compare.md#p4)**　 ·　 [PyBaMM benchmarks](teams/pybamm.md)　 ·　 [Diagnostics and second life](teams/battery-teams.md#when-is-a-second-test-worth-running)

## Technology portfolio

P1 through P5 are available for separate integration. P6 couples the particle and electrolyte solvers.

| Technology | Engineering task | Selected result |
| --- | --- | --- |
| **[P1 · Battery Model Accuracy & Error Control](briefs/P1-Model-Accuracy.md)** | Catch errors that appear between reporting times. | **689 of 689** hidden breaches detected across 1,600 simulated stress intervals. Endpoint checks found none. |
| **[P2 · Battery Solver Verification & Benchmarking](briefs/P2-Solver-Verification.md)** | Check a solver release against matched reference values. | **42 of 42** configurations had lower peak errors on all three outputs than the archived PyBaMM runs. Both solvers met the limits. |
| **[P3 · High-Speed Electrochemical Particle Solver](briefs/P3-Particle-Solver.md)** | Calculate diffusion and filling in electrode particles. | **17.90×** the speed of direct PyBaMM-based evaluation on 1,167 windows and **1.007×** with response reuse. |
| **[P4 · Accelerated Electrolyte Transport Solver](briefs/P4-Electrolyte-Transport.md)** | Track ion transport and the electrolyte contribution to voltage. | The accelerated grid’s peak error was **46.4 times** ours on eight Samsung 30T profiles. |
| **[P5 · Battery State Identification & Diagnostics](briefs/P5-State-Diagnostics.md)** | Decide whether a short record needs a second measurement. | **141 of 141** new ambiguous pairs separated on repeat, up from 34 with the earlier protocol in simulations. |
| **[P6 · Integrated Electrochemical Simulation Engine](briefs/P3-P4-Integrated-Engine.md)** | Combine P3 and P4 to calculate terminal voltage under changing loads. | **2.56×** the speed of the full reference and **1.06×** the speed of the optimized reference in fast mode. |

**Evidence.** We compared our calculations with PyBaMM and local numerical implementations. Samsung and LG records supplied load inputs. We have no paired runs from Siemens, COMSOL or Ionworks. Platform names indicate proposed applications.

---

### Partner forum

Ask a question, propose a pilot or suggest an addition. A project can address a challenge outside P1–P6.

<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md"><img src="media/discuss.png" alt="Join discussion" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=engineering-challenge.yml"><img src="media/project.png" alt="Propose a project" width="184"></a>　<a href="https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues/new?template=suggestion.yml&amp;page=Portfolio"><img src="media/suggest.png" alt="Suggest an update" width="184"></a>

Everyone with access to this repository can read posts and replies. Use non-confidential examples. For sensitive details, [arrange a private discussion](pilot.md#private-contact).

[All discussions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/blob/main/forum.md)　 ·　 [Project requests and suggestions](https://github.com/invariant-research-lab/battery-modeling---diagnostics/issues)　 ·　 [Portfolio](README.md)　 ·　 [View PDF](Battery-Modeling-and-Diagnostics.pdf) · [Download PDF](https://github.com/invariant-research-lab/battery-modeling---diagnostics/raw/refs/heads/main/Battery-Modeling-and-Diagnostics.pdf)

## Full Technical Evaluation

<table>
<tr><td>
<p><strong>Want to check an individual benchmark or examine a difficult case?</strong></p>
<ul>
<li>Detailed numerical data and selected time series</li>
<li>Extended benchmark configurations and comparative timing tables</li>
<li>Additional verification cases and interactive demonstrations</li>
</ul>
<p><a href="ACCESS.md#request-evaluation-access"><img src="media/request-access.svg" width="270" alt="Request Evaluation Access"></a></p>
<p>Access is granted individually by invitation to a private GitHub repository. Core mathematical methods, proprietary algorithms and solver implementations remain confidential.</p>
</td></tr>
</table>

## License

You may download the materials and run the demos for internal evaluation. Product integration, production use and redistribution require separate permission, subject to the [evaluation license](LICENSE.md).
