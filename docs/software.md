# Software and repository catalog

This is a research catalog, not a confirmed dependency manifest. Choose one tool per job, verify licenses and supported versions, and record exact upstream commit/release IDs for reproducibility. Do not copy third-party code, data or model weights without checking their terms.

## 1. Primary starting points

| Project | Repository / documentation | Why useful | Priority |
|---|---|---|---|
| DynaPhos | [GitHub](https://github.com/neuralcodinglab/dynaphos) · [paper](https://doi.org/10.7554/eLife.85812) | Biologically informed differentiable cortical-vision simulation | First |
| Pulse2Percept | [GitHub](https://github.com/pulse2percept/pulse2percept) · [docs](https://pulse2percept.readthedocs.io/) | Alternative framework for modeling visual prosthesis percepts | First comparison |
| OpenCV | [GitHub](https://github.com/opencv/opencv) · [docs](https://docs.opencv.org/) | Video/image capture, calibration, edges, masks, simple geometry | First |
| NumPy | [GitHub](https://github.com/numpy/numpy) | Numeric arrays and metrics | First |
| Matplotlib | [GitHub](https://github.com/matplotlib/matplotlib) | Display frames and comparison panels | First |
| PyTorch | [GitHub](https://github.com/pytorch/pytorch) · [docs](https://pytorch.org/) | Neural models and accelerated inference | Simulator/model dependency |
| ViSEon | [GitHub](https://github.com/neuralcodinglab/viseon) | Research on optimized encoding for visual prostheses; GPL-3.0, evaluate separately | Later |
| BionicVisionXR | [GitHub](https://github.com/bionicvisionlab/BionicVisionXR) | Immersive simulation research in Unity; not an implant controller | Later |

DynaPhos is the first research target because it models cortical prosthetic visual perception and provides an upstream example workflow. Pulse2Percept is valuable for comparison; neither simulator alone validates what any person would see. Their outputs are not interchangeable without understanding the underlying models.

## 2. Scene perception and geometry

| Project | Repository | Use |
|---|---|---|
| Depth Anything V2 | [GitHub](https://github.com/DepthAnything/Depth-Anything-V2) | Estimated monocular depth; check model-specific license and metric scaling, never interpret as verified distance |
| DepthAI | [GitHub](https://github.com/luxonis/depthai-core) · [docs](https://docs.luxonis.com/) | Access Luxonis RGB/depth/IMU data; Python SDK version must match hardware |
| Open3D | [GitHub](https://github.com/isl-org/Open3D) | Point clouds, coordinate transformations, visualization |
| ORB-SLAM3 | [GitHub](https://github.com/UZ-SLAMLab/ORB_SLAM3) | Research alternative for visual-inertial localization; GPL terms, build complexity |
| SciPy | [GitHub](https://github.com/scipy/scipy) | Signal and numerical analysis |
| ONNX Runtime | [GitHub](https://github.com/microsoft/onnxruntime) | Optional portable model inference |
| TensorRT | [GitHub](https://github.com/NVIDIA/TensorRT) | Optional Jetson model optimization; check SDK/platform compatibility |

Start with image edges and contrast before adding learned detection models. This establishes a baseline that is easier to reproduce and debug.

## 3. Aerial sensing, simulation and robotics

| Project | Repository / documentation | Use |
|---|---|---|
| Flying Guide Dog | [GitHub](https://github.com/EckoTan0804/flying-guide-dog) · [paper](https://arxiv.org/abs/2108.07007) | Existing aerial guidance/scene segmentation research; inspect code offline, legacy dependencies; not validated navigation |
| Crazyflie Python library | [GitHub](https://github.com/bitcraze/crazyflie-lib-python) | Later microdrone experimentation |
| Crazyflie firmware | [GitHub](https://github.com/bitcraze/crazyflie-firmware) | Platform firmware reference |
| Crazyflie AI deck examples | [GitHub](https://github.com/bitcraze/aideck-gap8-examples) · [tutorial](https://www.bitcraze.io/documentation/tutorials/getting-started-with-aideck/) | Small-camera streaming and embedded vision examples |
| Crazyflie simulation | [GitHub](https://github.com/bitcraze/crazyflie-simulation) | Virtual aircraft experiments |
| CrazySim | [GitHub](https://github.com/gtfactslab/Llanes_ICRA2024) | Additional community simulation option listed by Bitcraze |
| PX4 | [GitHub](https://github.com/PX4/PX4-Autopilot) · [docs](https://docs.px4.io/) | Larger developer flight platform and software-in-the-loop |
| ArduPilot | [GitHub](https://github.com/ArduPilot/ardupilot) | Alternative autopilot ecosystem; select one |
| ROS 2 | [GitHub](https://github.com/ros2/ros2) · [docs](https://docs.ros.org/) | Later robotics messaging, transforms and sensor integration |
| Gazebo | [GitHub](https://github.com/gazebosim/gz-sim) | Physics and sensor simulation |
| MAVLink | [GitHub](https://github.com/mavlink/mavlink) | Robotics telemetry protocol |

Do not run autonomous guidance or follow-person demonstrations around humans. Start with prerecorded video and simulation. No road-crossing decisions based on this software.

## 4. Supporting research tools

- [JupyterLab](https://github.com/jupyterlab/jupyterlab): interactive experiments.
- [pandas](https://github.com/pandas-dev/pandas): metric logs.
- [pytest](https://github.com/pytest-dev/pytest): regression tests for data handling.
- [Brian2](https://github.com/brian-team/brian2): optional computational neuroscience.
- [MNE-Python](https://github.com/mne-tools/mne-python): optional analysis of legally obtained public neurophysiology datasets, not a physical neural interface.
- [GStreamer](https://gstreamer.freedesktop.org/): optional later video transport.

## 5. Setup for initial research

Use a dedicated Python virtual environment on the existing computer. Start with an upstream simulator's official installation guidance and supported Python version, preferably CPU-compatible where available. Do not assume one environment can host every listed package.

Suggested sequence:
1. Open the upstream README and confirm the license, supported Python/PyTorch versions and hardware requirements.
2. Run the official offline example with a fixed seed if supported.
3. Capture a single camera frame using OpenCV in a separate small project.
4. Review simulator input shapes, data ranges and configuration assumptions.
5. Compare simulated outputs offline; save input and output, timestamps, environment versions and configuration.
6. Document the result with [the experiment template](../experiments/TEMPLATE.md).

When the first code is available, add reproducible installation commands and a locked dependency manifest for that specific implementation. The repository currently contains documentation only.

## 6. Integration and licensing notes

- Separate capture, perception and simulation modules; keep the latter disconnected from physical stimulation hardware.
- Pin upstream versions/revisions after a successful baseline.
- Some packages and model weights have different licensing terms. Study GPL research tools in isolation until compatibility with the project's Apache-2.0 license is assessed.
- Review licenses for datasets, images and code separately.
- Record provenance and cite papers when republishing experiment results.
- No integration, hardware compatibility or measured performance has been demonstrated yet.
