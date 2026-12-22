# Research reading list and evidence

This initial bibliography distinguishes clinical evidence, simulation and aerial guidance. It is a starting point, not a systematic literature review.

## Artificial vision and neuroprosthetics

| Reference | What to learn | Link |
|---|---|---|
| Fernández et al., 2021, JCI, 131(23):e151331 | Human proof-of-concept evidence for limited cortical visual percepts in a single participant; interpret within study limitations | [DOI](https://doi.org/10.1172/JCI151331) |
| van der Grinten et al., 2024, eLife, 13:e85812 | Model assumptions, temporal/visual characteristics of simulated cortical perception, and differentiable optimization | [DOI](https://doi.org/10.7554/eLife.85812) · [DynaPhos](https://github.com/neuralcodinglab/dynaphos) |
| Beyeler, Boynton, Fine & Rokem, 2017, SciPy proceedings | Framework for simulating bionic vision | [DOI](https://doi.org/10.25080/shinma-7f4c6e7-00c) · [Pulse2Percept](https://github.com/pulse2percept/pulse2percept) |
| Kasowski & Beyeler, 2022, Augmented Humans | Immersive simulated prosthetic vision research methodology | [DOI](https://doi.org/10.1145/3519391.3522752) · [BionicVisionXR](https://github.com/bionicvisionlab/BionicVisionXR) |
| Cortigent Orion program | Example of investigational cortical prosthesis; distinguish manufacturer reporting from independently replicated evidence | [Program](https://cortigent.com/orion-visual-cortical-prosthesis-system/) |
| Monash Vision Group Gennaris | External sensing and wireless cortical prosthesis concept; planned clinical studies, not a product recommendation | [Technology](https://www.monash.edu/bioniceye/technology) |

## Aerial accessibility research

| Reference | Relevance | Link |
|---|---|---|
| Tan et al., 2021, Flying Guide Dog | Drone imagery, walkway segmentation, and traffic-light recognition as research into mobility assistance; does not restore visual perception | [Preprint](https://arxiv.org/abs/2108.07007) · [Implementation](https://github.com/EckoTan0804/flying-guide-dog) |
| Zhang et al., 2024, Sensors 24(1):297, Aerial Guide Dog | Indoor aerostat-based directional guidance with physical feedback; distinguish guidance from vision | [DOI](https://doi.org/10.3390/s24010297) |

## Reading sequence

1. Read the 2021 human cortical-vision paper to understand both demonstrated capabilities and limits.
2. Read DynaPhos to understand how researchers approximate visual percepts in software.
3. Read Pulse2Percept and compare simulator assumptions; use the official examples.
4. Read the two aerial guidance studies and ask what an aerial viewpoint adds compared with a wearable camera.
5. Review official clinical program descriptions. Record unresolved research questions rather than assuming hardware is purchasable.
6. Read the [software catalog](../docs/software.md) for candidate implementation tools.

## Literature note template

- Full citation, DOI or URL:
- Date read:
- Study type (clinical, preclinical, simulation, engineering demonstration, review):
- Research question:
- Participants or data source (where applicable):
- What was actually demonstrated:
- Limitations and uncertainty:
- Relevance to Af'feris:
- Follow-up experiment or question:

Sources listed here are independent research; no affiliation or endorsement is implied.
