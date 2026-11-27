---
name: esp32-control-and-web-interfaces
description: Design a local web control surface for ESP32-based devices, including Wi-Fi setup, command transport, telemetry, and safe actuator control.
metadata:
  author: Bayazid Habib Siddikee
  category: Embedded Web Control
  source_projects: "Tools: ESP32, Arduino/C++, HTML/CSS/JavaScript, WebSocket/HTTP, PWM, motor drivers. Source projects: cosmos, Super-car, Semi-Autonomous-Weeding-Robot, CupCake."
  status: "portfolio skill; adapt and validate per project"
---

# ESP32 Control & Web Interfaces

## Purpose
Build a browser-based control panel for a nearby ESP32 device without requiring a native mobile app for basic operation.

## Use when
A prototype needs local Wi-Fi control, live status, motor/servo commands, camera streams, or device setup.

## Inputs
Board variant, pin map, actuator driver, network mode, command set, telemetry fields, and safe operating envelope.

## Workflow
1. Confirm the exact ESP32 variant and reserve camera, flash, boot, UART, and peripheral pins.
2. Define a small command protocol with typed fields, ranges, acknowledgements, and error responses.
3. Choose SoftAP or station mode and document the local address and onboarding flow.
4. Build a responsive page with explicit connection state, telemetry freshness, and disabled controls while disconnected.
5. Implement bounded PWM/servo commands and non-blocking control loops.
6. Add command timeouts, watchdog behavior, emergency stop, and safe output states.
7. Test reconnects, malformed commands, stale telemetry, and power interruption.

## Deliverables
Firmware interface, local web UI, protocol specification, wiring/pin notes, and test matrix.

## Validation
Check range validation, connection recovery, latency under normal Wi-Fi conditions, output limits, and safe behavior after client disconnect.

## Guardrails
Do not expose an unauthenticated actuator controller to the public internet. Avoid hard-coded credentials. Verify pin boot constraints and power design for each board.

## Source projects
cosmos, Super-car, Semi-Autonomous-Weeding-Robot, CupCake.
