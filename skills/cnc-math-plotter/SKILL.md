---
name: cnc-math-plotter
description: Translate a mathematical expression into a bounded toolpath and a machine-control workflow, with coordinate mapping, motion constraints, and repeatable plotting checks.
metadata:
  author: Bayazid Habib Siddikee
  category: Mechatronics / CNC
  source_projects: "Tools: Python, geometry, CNC motion concepts, Telegram integration, microcontroller control. Source projects: CNC-Math-Plotter, CNC_math_plotter."
  status: "portfolio skill; adapt and validate per project"
---

# CNC Math Plotting & Motion Workflow

## Purpose
Create a pipeline that turns a user-supplied equation into a physical drawing using a plotter or CNC-style motion platform.

## Use when
A project needs mathematical curve plotting, coordinate conversion, pen/marker actuation, or remote job submission.

## Inputs
Equation syntax, plot bounds, machine travel, steps-per-unit, feed limits, pen/tool offset, and communication channel.

## Workflow
1. Define a safe expression grammar; parse expressions rather than evaluating arbitrary code.
2. Sample the curve over a bounded domain and handle discontinuities explicitly.
3. Map mathematical coordinates into machine coordinates with scale, origin, and axis direction documented.
4. Clip points to the workspace and reject out-of-range paths.
5. Convert the path into ordered motion segments with conservative speed/acceleration limits.
6. Add pen-up/pen-down sequencing and a dry-run preview.
7. Send jobs through a reliable command queue and acknowledge completion/failure.
8. Compare the plotted result against the preview and refine calibration.

## Deliverables
Expression parser, path preview, coordinate transform, motion plan, job protocol, and calibration worksheet.

## Validation
Test simple lines, circles, discontinuities, edge clipping, interrupted jobs, and repeated origin return.

## Guardrails
Do not run unbounded user expressions or unverified G-code on a machine. Start with pen-up simulation and low-speed tests.

## Source projects
CNC-Math-Plotter, CNC_math_plotter.
