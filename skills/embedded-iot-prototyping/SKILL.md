---
name: embedded-iot-prototyping
description: Plan and prototype connected embedded systems using Arduino-class boards, ESP32, serial links, sensors, actuators, and lightweight services.
metadata:
  author: Bayazid Habib Siddikee
  category: Embedded / IoT
  source_projects: "Tools: Arduino, ESP32, ATmega, Raspberry Pi, Python, serial communication. Source projects: Semi-Autonomous-Weeding-Robot, CupCake, Super-car, web_based_terminal, cosmos."
  status: "portfolio skill; adapt and validate per project"
---

# Embedded & IoT Prototyping

## Purpose
Turn an embedded-device idea into a testable hardware/software prototype with explicit interfaces, power assumptions, firmware boundaries, and a repeatable bring-up plan.

## Use when
A project combines a microcontroller, sensors, actuators, serial or wireless communication, and a host application.

## Inputs
- Functional requirements and operating environment
- Board and peripheral datasheets, voltage/current limits, pin constraints
- Communication requirements and expected update rates
- Available test equipment and safety constraints

## Workflow
1. Convert the idea into inputs, outputs, operating states, and failure states.
2. Draw a block diagram and interface table before selecting pins.
3. Check logic levels, regulator headroom, peak current, grounding, boot-strapping pins, and thermal limits.
4. Separate hardware drivers, protocol handling, application logic, and diagnostics.
5. Bring up one subsystem at a time; log raw sensor and command data.
6. Add watchdogs, timeouts, safe defaults, and a physical stop path where motion or energy is involved.
7. Record a tested wiring map, firmware build steps, and known limitations.

## Deliverables
System block diagram, pin/interface map, firmware skeleton, test checklist, bring-up notes, and a concise bill of materials.

## Validation
Verify power rails under load, reset/boot behavior, communication loss handling, sensor plausibility, actuator direction, and repeatability after power cycling.

## Guardrails
Never infer pin compatibility from board names alone. Confirm datasheets. Do not connect motors or high-current loads directly to MCU pins. Treat prototype status honestly.

## Source projects
Semi-Autonomous-Weeding-Robot, CupCake, Super-car, web_based_terminal, cosmos.
