# Neural-interface research

Af'feris ultimately investigates actual artificial visual perception, rather than only navigation cues. That aspiration is grounded in emerging neuroprosthetics research, but the project has no clinical system or access to an implant.

## What artificial perception means

A visual prosthesis attempts to communicate visual information through a biological visual pathway. In cortical approaches, researchers aim to bypass impaired structures earlier in that pathway by interfacing with the visual cortex. Experimental participants may perceive spots or patterns of light (phosphenes). These are not equivalent to a continuous, natural visual scene. Outcomes depend on the technology and the individual's visual system, among other factors.

Simulation models predict or approximate possible percepts; a successful demo on a display does not establish the experience of a blind person.

## Relevant programs and evidence

| Program | Institution | Evidence / status | Relevance |
|---|---|---|---|
| Intracortical human visual cortex study (CORTIVIS-related research) | Fernández and collaborators | 2021 peer-reviewed report in one blind participant; limited pattern recognition and discrimination of shapes/letters and boundaries | Evidence of experimentally induced visual perception, not generalizable natural sight |
| Orion | Cortigent, USA | Manufacturer reports completed long-term early feasibility follow-up; investigational, not approved for commercial sale | External camera/processor-to-cortical approach |
| Gennaris | Monash Vision Group / Alfred Health, Australia | Official research pages describe development of a wireless system and planning for a first-in-human study | Relevant system concept: external imaging, feature processing and wireless implant |
| DynaPhos | Neural Coding Lab and collaborators | Peer-reviewed computational cortical-percept model and open repository | Independent offline research on encoding |
| Pulse2Percept | Bionic Vision Lab and collaborators | Open simulation framework | Comparing simulated perception models |

Source and status references:
- Fernández et al. (2021), *Journal of Clinical Investigation*, 131(23):e151331. [DOI](https://doi.org/10.1172/JCI151331).
- [Cortigent Orion program](https://cortigent.com/orion-visual-cortical-prosthesis-system/).
- [Monash Vision Group](https://www.monash.edu/bioniceye), [technology overview](https://www.monash.edu/bioniceye/technology).
- [DynaPhos publication](https://doi.org/10.7554/eLife.85812) and [code](https://github.com/neuralcodinglab/dynaphos).
- [Pulse2Percept](https://github.com/pulse2percept/pulse2percept).

Program status can change; consult the institution and clinical trial records before outreach. No commercial availability, partnership or interoperability is claimed.

## What Af'feris can investigate independently

- Capture and represent camera imagery.
- Compare models of artificial visual perception in software.
- Compare grayscale, contrast, edge and depth representations without applying any signals to a person.
- Measure robustness, latency, spatial consistency and feature retention in simulations.
- Document limitations and identify questions for qualified neuroscientists.

## What requires institutional collaboration

- Selecting medically appropriate neural interfaces for a specific condition.
- Validating models against ethically collected clinical data.
- Evaluating how a person interprets artificial percepts.
- Clinical device integration, safety analysis, consent, monitoring and approved protocols.

No construction, sourcing or use of invasive neural stimulators is part of the independent project. Do not attempt homemade interfaces or human electrical stimulation. Use existing independent clinical systems only within properly authorized research led by qualified institutions.

## Questions for future collaborators

1. What open benchmarks and public, appropriately licensed data best represent current cortical vision research?
2. Which simulator assumptions should a software team understand to avoid misleading conclusions?
3. How should environmental information be prioritized to suit the constraints of validated interfaces?
4. How might a moving or elevated camera perspective influence spatial perception?
5. What evaluation tasks, chosen with blind participants and mobility researchers, are meaningful and acceptable?
6. How can multidisciplinary engineering work be shared without making unvalidated medical claims?

See [research references](references.md) and [safety](../SAFETY.md).
