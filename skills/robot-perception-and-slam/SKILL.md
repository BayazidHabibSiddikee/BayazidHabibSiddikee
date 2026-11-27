---
name: robot-perception-and-slam
description: Build a practical perception workflow for mobile robots using camera geometry, inertial sensing, odometry, mapping concepts, and measurable validation.
metadata:
  author: Bayazid Habib Siddikee
  category: Robotics / Perception
  source_projects: "Tools: Python, OpenCV, IMU, encoders, RGB-D/ToF cameras, SLAM concepts. Source projects: Semi-Autonomous-Weeding-Robot, OpenCV-Deaf."
  status: "portfolio skill; adapt and validate per project"
---

# Robot Perception, Localization & SLAM

## Purpose
Turn raw sensor streams into useful robot state estimates and perception outputs, with calibration and uncertainty treated as first-class concerns.

## Use when
A robot needs row detection, obstacle awareness, camera-based localization, depth processing, or a mapping prototype.

## Inputs
Sensor models, mounting geometry, calibration data, sample recordings, expected environment, and target update rate.

## Workflow
1. Document coordinate frames, timestamps, units, and sensor data validity rules.
2. Calibrate camera intrinsics/extrinsics and verify depth scale where applicable.
3. Build preprocessing and visualization tools before training or tuning models.
4. Establish a baseline using deterministic geometry or classical vision.
5. Add learned perception only where it improves a measured baseline.
6. Fuse perception with odometry/IMU using explicit freshness and confidence checks.
7. Record datasets and replay them offline for repeatable debugging.
8. Evaluate false positives, missed detections, latency, and behavior under lighting changes.

## Deliverables
Sensor contract, calibration notes, processing pipeline, replay harness, metrics report, and integration interface.

## Validation
Use held-out recordings and controlled test scenes. Report dataset scope, confusion matrix or geometric error, processing latency, and failure cases.

## Guardrails
Do not treat a neural-network prediction as ground truth. Never hide sensor dropouts; propagate invalid or stale status to the controller.

## Source projects
Semi-Autonomous-Weeding-Robot, OpenCV-Deaf.
