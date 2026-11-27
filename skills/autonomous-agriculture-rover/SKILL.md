---
name: autonomous-agriculture-rover
description: Structure a semi-autonomous field rover around localization, crop-row perception, mission states, safety interlocks, and remote supervision.
metadata:
  author: Bayazid Habib Siddikee
  category: Robotics / Autonomy
  source_projects: "Tools: Raspberry Pi, ESP32, Python, IMU, wheel encoders, RGB-D/ToF, FastAPI, WebSocket, Android. Source project: Semi-Autonomous-Weeding-Robot."
  status: "portfolio skill; adapt and validate per project"
---

# Autonomous Agriculture Rover Engineering

## Purpose
Develop a modular field-robot architecture that can navigate a bounded work area while remaining observable and safe under sensor, network, or actuator faults.

## Use when
Designing an agricultural rover, inspection robot, or other low-speed outdoor mobile platform.

## Inputs
Chassis geometry, wheel/drive data, sensor inventory, field boundary, row spacing, treatment tool, compute hardware, and emergency-stop requirements.

## Workflow
1. Split the system into perception, localization, mission planning, motion control, treatment, communications, and operator UI.
2. Establish coordinate frames and sensor calibration procedures.
3. Fuse wheel encoder odometry with IMU heading; record uncertainty and sensor freshness.
4. Model missions as explicit states with guarded transitions and recoverable checkpoints.
5. Enforce field-boundary constraints and obstacle/fault stops independently of high-level planning.
6. Separate high-level Raspberry Pi logic from the microcontroller motor/watchdog layer.
7. Add a live operator console with telemetry age, current state, faults, and a clear stop command.
8. Validate in simulation and controlled low-speed tests before field operation.

## Deliverables
Architecture diagram, mission state chart, interface contract, test plan, calibration checklist, and operator workflow.

## Validation
Test encoder loss, stale camera frames, invalid range readings, serial disconnect, E-stop activation, boundary approach, pause/resume, and power recovery.

## Guardrails
A simulation is not proof of field readiness. Never claim autonomy or safety certification without physical evidence. Keep emergency stopping independent of the UI.

## Source project
Semi-Autonomous-Weeding-Robot.
