[Overview](README.md)　 ·　 [Selected results](results/README.md)　 ·　 [Request Evaluation Access](ACCESS.md)

# Battery applications

Choose the decision closest to your work, then open a component to review the available evidence. These are potential applications. Platform names identify comparison contexts and do not imply endorsement.

## Platforms

| Application | Engineering decision | Components | Evidence |
| --- | --- | --- | --- |
| Siemens Simcenter Amesim | Replay a drive cycle without changing the load | [P4](briefs/P4-Electrolyte-Transport.md) · [P2](briefs/P2-Solver-Verification.md) · [P6](briefs/P3-P4-Integrated-Engine.md) | Amesim comparison proposed |
| COMSOL Multiphysics | Preserve voltage peaks in a smaller export | [P1](briefs/P1-Model-Accuracy.md) · [P2](briefs/P2-Solver-Verification.md) · [P4](briefs/P4-Electrolyte-Transport.md) | Archived COMSOL curves |
| Ionworks | Choose an informative measurement plan | [P5](briefs/P5-State-Diagnostics.md) · [P3](briefs/P3-Particle-Solver.md) · [P2](briefs/P2-Solver-Verification.md) | Local simulation · host run proposed |
| PyBaMM | Compare the same particle outputs and tolerances | [P3](briefs/P3-Particle-Solver.md) · [P2](briefs/P2-Solver-Verification.md) | Direct PyBaMM comparison |
| MATLAB and Simulink workflows | Test a reporting rule against a dense trace | [P1](briefs/P1-Model-Accuracy.md) · [P2](briefs/P2-Solver-Verification.md) · [P6](briefs/P3-P4-Integrated-Engine.md) | Integration proposal |
| Digital twins and simulation services | Estimate when a faster component helps the full job | [P3](briefs/P3-Particle-Solver.md) · [P4](briefs/P4-Electrolyte-Transport.md) · [P6](briefs/P3-P4-Integrated-Engine.md) | Local workload timings |

## Cell makers

| Application | Engineering decision | Components | Evidence |
| --- | --- | --- | --- |
| Cell testing with Samsung load records | Qualify electrolyte response to measured loads | [P4](briefs/P4-Electrolyte-Transport.md) · [P1](briefs/P1-Model-Accuracy.md) · [P6](briefs/P3-P4-Integrated-Engine.md) | Samsung 30T load histories |
| Repeated simulation with LG records | Budget particle computation for repeated jobs | [P3](briefs/P3-Particle-Solver.md) · [P2](briefs/P2-Solver-Verification.md) | LG M50T replay |

## Controls

| Application | Engineering decision | Components | Evidence |
| --- | --- | --- | --- |
| Battery management systems | Catch a missed voltage excursion | [P1](briefs/P1-Model-Accuracy.md) · [P2](briefs/P2-Solver-Verification.md) · [P5](briefs/P5-State-Diagnostics.md) | Simulated model check |
| Fast charging and power electronics | Audit current changes at charge transitions | [P2](briefs/P2-Solver-Verification.md) · [P1](briefs/P1-Model-Accuracy.md) · [P3](briefs/P3-Particle-Solver.md) · [P6](briefs/P3-P4-Integrated-Engine.md) | Particle and sampling controls |

## Diagnostics

| Application | Engineering decision | Components | Evidence |
| --- | --- | --- | --- |
| Reconditioning and second life | Decide which batteries need a longer test | [P5](briefs/P5-State-Diagnostics.md) · [P1](briefs/P1-Model-Accuracy.md) | Simulation → physical pilot |
| Engineering and cloud services | Separate model verification from fleet triage | [P1](briefs/P1-Model-Accuracy.md) · [P5](briefs/P5-State-Diagnostics.md) · [P6](briefs/P3-P4-Integrated-Engine.md) | Proposed research and service pilots |
| Battery intake and refurbishment | Distinguish a useful retest from repeated uncertainty | [P5](briefs/P5-State-Diagnostics.md) · [P2](briefs/P2-Solver-Verification.md) | Simulated repeat protocol |

## Storage

| Application | Engineering decision | Components | Evidence |
| --- | --- | --- | --- |
| Stationary storage and BESS | Check whether dispatch order changes a result | [P6](briefs/P3-P4-Integrated-Engine.md) · [P4](briefs/P4-Electrolyte-Transport.md) · [P1](briefs/P1-Model-Accuracy.md) | Cell-level order controls |

## Validation

| Application | Engineering decision | Components | Evidence |
| --- | --- | --- | --- |
| Cell testing laboratories | Measure the value of extra observations | [P5](briefs/P5-State-Diagnostics.md) · [P2](briefs/P2-Solver-Verification.md) | Simulated measurement plans |
| Cycler data and BDF tools | Keep current history intact through file conversion | [P2](briefs/P2-Solver-Verification.md) · [P4](briefs/P4-Electrolyte-Transport.md) | Recorded current replay |
| Solver release engineering | Recheck a numerical release before deployment | [P2](briefs/P2-Solver-Verification.md) · [P3](briefs/P3-Particle-Solver.md) · [P1](briefs/P1-Model-Accuracy.md) | Archived release comparisons |
| Research labs and independent modelers | Check grid resolution before attributing an error | [P4](briefs/P4-Electrolyte-Transport.md) · [P2](briefs/P2-Solver-Verification.md) · [P6](briefs/P3-P4-Integrated-Engine.md) | Local finite-element check |

## Mobility

| Application | Engineering decision | Components | Evidence |
| --- | --- | --- | --- |
| Vehicle and pack engineering | Choose a cell model for a drive-cycle study | [P6](briefs/P3-P4-Integrated-Engine.md) · [P4](briefs/P4-Electrolyte-Transport.md) · [P1](briefs/P1-Model-Accuracy.md) | Coupled cell simulations |
| Fleet diagnostics and service | Decide which telemetry records need review | [P5](briefs/P5-State-Diagnostics.md) · [P1](briefs/P1-Model-Accuracy.md) · [P2](briefs/P2-Solver-Verification.md) | Simulated record screening |
