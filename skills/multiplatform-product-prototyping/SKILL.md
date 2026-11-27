---
name: multiplatform-product-prototyping
description: Plan a product that spans web, desktop, Android, embedded hardware, and backend services with clear interfaces and staged integration.
metadata:
  author: Bayazid Habib Siddikee
  category: Product Engineering / Integration
  source_projects: "Tools: Kotlin, Flutter, C++, Qt, React, FastAPI, ESP32, WebSocket, Docker. Source projects: CupCake, SwordFish, SwordFish-android, Super-car, Semi-Autonomous-Weeding-Robot."
  status: "portfolio skill; adapt and validate per project"
---

# Cross-Platform Product Prototyping

## Purpose
Coordinate a multi-surface product so its mobile, desktop, browser, backend, and hardware components share stable contracts.

## Use when
A product has more than one client, platform, or hardware interface and needs an incremental integration plan.

## Inputs
User journeys, target platforms, shared data model, device protocols, backend services, and deployment constraints.

## Workflow
1. Map user journeys across each platform and define what must work offline.
2. Identify shared domain models and versioned API/protocol contracts.
3. Assign ownership to UI, backend, storage, and device layers.
4. Build a thin vertical slice before implementing every screen.
5. Add authentication, local persistence, reconnect behavior, and migrations.
6. Create platform-specific build and packaging instructions.
7. Automate tests for protocol compatibility and critical user flows.
8. Release in stages with known limitations and rollback paths.

## Deliverables
Platform matrix, architecture diagram, API/protocol contract, integration milestones, and release checklist.

## Validation
Test clean install, offline mode, reconnects, schema upgrades, and client/server version mismatch.

## Guardrails
Do not assume a feature implemented on one platform exists on another. Clearly mark platform parity and incomplete modules.

## Source projects
CupCake, SwordFish, SwordFish-android, Super-car, Semi-Autonomous-Weeding-Robot.
