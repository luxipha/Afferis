# Proposed architecture

Af'feris is a modular research system for artificial vision. The external eye can be a webcam, a wearable camera, a stereo camera or eventually an autonomous aerial device; the research objective is meaningful visual perception rather than flight itself.

## Data flow

```mermaid
flowchart TD
  A[Camera or recorded media] --> B[Capture and calibration]
  B --> C[Scene perception]
  C --> D[User-relative spatial representation]
  D --> E[Visual feature selection and encoding]
  E --> F[Offline artificial vision simulator]
  F --> G[Evaluation and visualization]
  E -. Future institutional research only .-> H[Validated neuroprosthesis interface]
  I[Telemetry and timestamps] --> D
  J[Quality and confidence checks] --> C
  J --> E
```

The dotted path is conceptual and is not implemented or authorized. The simulator does not communicate with a person or implant.

## Subsystems

| Module | Input | Output | Initial implementation |
|---|---|---|---|
| Capture | USB camera, video or image | Timestamped RGB frames | OpenCV |
| Calibration | Camera metadata and calibration targets | Intrinsics, distortion model | OpenCV calibration |
| Perception | RGB frames; optional depth | Edges, masks, objects, depth and confidence | Classical CV baseline, then optional learned models |
| Spatial mapping | Calibrated images, depth, camera pose | User-relative scene representation, visibility flags | Static paired-camera experiment, then Open3D / SLAM |
| Visual encoding | Scene features, task context | Model-specific simulated input representation | Grayscale/contrast/edge baselines |
| Percept simulation | Encoded representation and simulator configuration | Predicted percept visualization | DynaPhos or Pulse2Percept in an isolated environment |
| Evaluation | Frames, simulated percepts, timestamps | Metrics, logs and screenshots | NumPy, pandas, notebooks |
| Robotics (later) | Motion commands and aircraft telemetry | Camera stream and pose records | Crazyflie or PX4 simulation; independent safety controls |

## Interfaces and data conventions (proposal)

Define a small, versioned schema before building multiple services. For the desktop MVP, one Python process and simple data classes are sufficient.

| Record | Suggested fields |
|---|---|
| Frame | frame_id, source_id, monotonic timestamp, dimensions, color order, pixels |
| Calibration | camera_id, intrinsics, distortion model, calibration version |
| Depth | frame_id, depth units, map, valid mask, confidence, method |
| Pose | timestamp, frame identifiers, position/orientation, coordinate convention, uncertainty |
| Visual representation | frame_id, representation type, dimensions, normalisation, config ID |
| Simulation result | frame_id, simulator version, config ID, output image, processing time |

These records describe software data only. They contain no physical stimulation commands or device settings. Store image, pose and configuration timestamps; reject mismatched or stale data rather than pretending it is current.

## Perspective and spatial accuracy

An aerial camera does not look from the person's eyes. Parallax, occlusion, camera movement, and unknown user orientation can distort the apparent scene. Compare a camera near eye height with elevated viewpoints using calibrated, stationary targets first. A hidden region stays unknown; do not hallucinate unseen geometry. Maintain a clear distinction between measured stereo depth and inferred monocular depth.

## Failure handling

| Failure mode | Expected behaviour |
|---|---|
| No image or stale frames | Display unavailable status; stop updating visualizations |
| Poor lighting / motion blur | Mark quality limitation; log the frame |
| Depth unavailable or uncertain | Preserve invalid mask; no fabricated distances |
| Pose/time mismatch | Disable user-relative transformation for that frame |
| Model inference failure | Log error; use explicitly identified offline baseline if valid |
| Data link or battery loss | Terminate the controlled experiment; aircraft safety system remains independent |
| Simulator error | Fail closed, record exception; never route output to a human interface |

## Evaluation

Start with static geometric shapes, doorway/obstacle outlines and a recorded indoor scene with permission. Compare representations on identical inputs and report software performance (capture-to-display delay, frame rate, dropped frames, temporal stability, and feature retention). These are engineering measures, not measures of real human visual acuity or safe mobility.

## Open research problems

- Which visual features retain the most useful information at limited simulated resolution?
- How much does camera-to-user perspective mismatch matter?
- Which scene details are lost by semantic simplification?
- Can a small embedded system process the pipeline reliably within power and thermal limits?
- Does a mobile camera offer enough benefit to justify its noise, weight, flight risk and limited battery endurance?
- How do simulation assumptions differ from individual experiences of artificial vision?

The future neural-interface pathway requires qualified research collaborators and validation. See [neural interfaces](../research/neural-interfaces.md) and [safety](../SAFETY.md).
