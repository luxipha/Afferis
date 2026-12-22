# Af'feris development roadmap

> Status: research foundation, 22 December 2026. All milestones below are proposed, not completed. Progress depends on evidence, not calendar deadlines.

## Research question

Can images captured outside the body be transformed into a representation that could meaningfully support artificial visual perception through a future validated neuroprosthesis?

The first objective is computational feasibility. It is not to demonstrate restored sight.

## Milestones

| Phase | Deliverable | Exit evidence |
|---|---|---|
| 0 — Foundation | Research and architecture documents | Sources, hypotheses, constraints and safety boundaries recorded |
| 1 — Desktop simulation | Image/video-to-simulated-percept pipeline | A reproducible example, input/output recordings, latency measurements, documented dependencies |
| 2 — Visual encoding | Compare direct grayscale, edge-based, contrast-enhanced and depth-informed representations | Same test scenes, fixed simulator configuration, objective image/feature metrics and documented trade-offs |
| 3 — Spatial perception | Calibrated stereo depth and user-relative perspective experiments | Camera calibration, depth error against known distances, uncertainty/failure logs |
| 4 — Embedded prototype | Run the pipeline on a selected edge platform | Measured frame rate, end-to-end latency, power, thermal behaviour, data-drop handling |
| 5 — External aerial eye | Compare wearable, stationary and aerial cameras in simulation, then controlled research-area flight | Quantified perspective errors, data-link loss tests, safe flight review and comparison with simpler platforms |
| 6 — Research collaboration | Discuss encoding and feasibility with established neuroprosthetics laboratories and blind advisors | Documented research questions, independently reviewed proposal, approvals where required |
| 7 — Future clinical translation | Institution-led feasibility research only, if justified | Formal clinical, ethical and regulatory oversight; no independent human experimentation |

## First seven one-hour sessions

- [ ] Day 1: Read the [DynaPhos paper](https://doi.org/10.7554/eLife.85812), its repository and license. Record questions.
- [ ] Day 2: Set up an isolated Python environment and run an upstream simulator example unchanged. Save versions and output.
- [ ] Day 3: Capture a webcam frame or a public-domain sample image with OpenCV. Record acquisition timestamps.
- [ ] Day 4: Create a display-only grayscale/edge representation. Keep the original frame available for comparison.
- [ ] Day 5: Investigate the simulator's input assumptions; adapt a test image to its documented offline simulation API, not a physical device.
- [ ] Day 6: Process a short recorded clip; measure latency, dropped frames, and stability.
- [ ] Day 7: Write an experiment report using [the template](experiments/TEMPLATE.md). Decide what to tackle next.

If the simulator takes longer to configure, repeat the setup session; do not compress safety or validation steps to meet the schedule.

## Next experiment backlog

| ID | Question | Proposed evidence |
|---|---|---|
| E001 | Can a camera image reach a simulator reproducibly? | Original and simulated output, dependency lock, processing time |
| E002 | Does emphasizing boundaries improve feature retention compared with grayscale? | Fixed scene set, matched settings, comparative plots |
| E003 | What does lower spatial resolution remove? | Multi-resolution comparison on simple static objects |
| E004 | How do changing light and motion affect output stability? | Recorded scene sequence and frame-to-frame metrics |
| E005 | Does measured stereo depth improve foreground/background distinction? | Known-distance targets, depth confidence and error logs |
| E006 | How does an elevated view differ from a user-height view? | Recorded paired views, coordinate/perspective error assessment |

## Decision gates

- Do not buy a drone until a camera-to-simulation baseline is working and an aerial viewpoint has a measurable research purpose.
- Choose the lowest-cost computing platform that meets measured requirements.
- Treat AI depth and detection predictions as uncertain; never use prototype output as a person's sole mobility aid.
- Keep physical neural stimulation outside this repository's independent prototyping scope. Research collaboration is not authorization for human testing.

See [architecture](docs/architecture.md), [hardware](docs/hardware.md), [software](docs/software.md) and [safety](SAFETY.md).
