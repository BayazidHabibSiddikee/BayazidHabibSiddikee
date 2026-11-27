---
name: native-desktop-browser-tools
description: Plan native desktop utilities and research browsers with integrated document tools, privacy controls, packaging, and cross-platform build considerations.
metadata:
  author: Bayazid Habib Siddikee
  category: Desktop / Product Engineering
  source_projects: "Tools: C++, Qt6, QtWebEngine, PySide6, Python, CMake, Linux packaging. Source projects: SwordFish, SwordFish-android, CyberPaper."
  status: "portfolio skill; adapt and validate per project"
---

# Native Desktop Apps & Research Browser Tools

## Purpose
Design a desktop application that integrates browsing or productivity workflows into a cohesive native interface.

## Use when
Building a browser shell, file/document utility, desktop dashboard, or cross-platform engineering tool.

## Inputs
Target operating systems, user workflows, native dependencies, security requirements, packaging targets, and update strategy.

## Workflow
1. Define the core user journeys and distinguish essential features from optional tools.
2. Choose a native framework and document platform-specific dependencies.
3. Separate UI, browser/content engine, tool services, persistence, and OS integration.
4. Treat downloaded files and web content as untrusted input.
5. Keep credentials in the platform's secure storage where available.
6. Implement private-mode and data-retention behavior explicitly; do not imply privacy guarantees that are not tested.
7. Add packaging scripts, dependency checks, release artifacts, and smoke tests.
8. Verify keyboard navigation, failure states, and resource use on target platforms.

## Deliverables
Application architecture, feature map, packaging checklist, security notes, and release test plan.

## Validation
Test clean installs, upgrades, missing optional dependencies, private browsing behavior, and platform-specific builds.

## Guardrails
A browser with privacy features is not automatically anonymous or secure. State external service dependencies and telemetry behavior accurately.

## Source projects
SwordFish, SwordFish-android, CyberPaper.
