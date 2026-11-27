---
name: desktop-hud-workspace-automation
description: Build a lightweight Linux desktop overlay with system telemetry, launcher controls, visual graphs, and audio-reactive elements while respecting normal window interaction.
metadata:
  author: Bayazid Habib Siddikee
  category: Linux Desktop / UI
  source_projects: "Tools: Python, PySide6, i3, X11, picom, Graphviz, glava, shell scripts. Source project: CyberPaper."
  status: "portfolio skill; adapt and validate per project"
---

# Linux Desktop HUD & Workspace Automation

## Purpose
Create a desktop HUD that surfaces useful system state and shortcuts without blocking ordinary application windows.

## Use when
Customizing an i3/X11 workstation with an overlay, mission graph, system widgets, dock, or audio visualization.

## Inputs
Desktop environment, display resolution, compositor, window manager, telemetry sources, and interaction requirements.

## Workflow
1. Identify which panels are background overlays and which controls need mouse/keyboard input.
2. Define stacking order and focus behavior before building visuals.
3. Implement telemetry readers as small independent modules with timeouts.
4. Render graphs from structured data and provide safe fallback states when sources are unavailable.
5. Use click-through behavior only for purely decorative layers.
6. Keep launchers and quick settings accessible without stealing focus from normal windows.
7. Add configuration files and startup scripts that can be disabled cleanly.
8. Test multi-monitor layouts, compositor restarts, and window-manager reloads.

## Deliverables
Overlay architecture, theme/config files, startup scripts, telemetry widgets, and troubleshooting guide.

## Validation
Verify focus, click-through, stacking order, CPU use, and graceful behavior when optional tools are missing.

## Guardrails
The documented project targets X11; do not imply Wayland compatibility without a separate implementation and test.

## Source project
CyberPaper.
