---
name: fpv-rc-vehicle-design
description: Plan a compact RC vehicle integrating mechanical CAD, a carrier PCB, power distribution, motor/servo control, camera streaming, and phone-based operation.
metadata:
  author: Bayazid Habib Siddikee
  category: Mechatronics / Product Design
  source_projects: "Tools: ESP32-CAM, FreeCAD, KiCad, Arduino firmware, WebSocket, MJPEG, Li-ion battery/BMS. Source project: Super-car."
  status: "portfolio skill; adapt and validate per project"
---

# ESP32-CAM FPV RC Vehicle Design

## Purpose
Coordinate the mechanical, electrical, firmware, and control-interface design of a small FPV vehicle.

## Use when
Developing a compact RC car with camera streaming, wireless control, steering servo, drive motor, lighting, or onboard audio.

## Inputs
Chassis dimensions, motor/servo specifications, battery chemistry, camera board, driver ICs, radio range, and manufacturing constraints.

## Workflow
1. Establish a system block diagram and load budget.
2. Design mechanical layout around drivetrain, steering geometry, camera field of view, and service access.
3. Create a power tree with motor, logic, and peripheral rails sized for peak current.
4. Reserve boot-sensitive and camera-reserved MCU pins before assigning peripherals.
5. Design the carrier PCB and verify connectors, polarity, current paths, and test points.
6. Implement bounded drive/steering commands and a communication-loss failsafe.
7. Build a phone-friendly control page and separate video from control traffic where practical.
8. Validate each subsystem on a bench before full assembly.

## Deliverables
Mechanical assembly plan, BOM, PCB/pinout guide, firmware interface, mobile controller plan, and safety checklist.

## Validation
Check regulator temperature, brownout behavior, motor reversal, steering endpoints, video stability, and failsafe stop under link loss.

## Guardrails
Battery protection and current limits are mandatory. Do not use a regulator outside its thermal/current rating. Prototype documentation is not a commercial certification.

## Source project
Super-car.
