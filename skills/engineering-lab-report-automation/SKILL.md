---
name: engineering-lab-report-automation
description: Create structured engineering reports with source-grounded drafting, circuit simulation artifacts, OCR, formatting checks, and explicit verification stages.
metadata:
  author: Bayazid Habib Siddikee
  category: Engineering / Documentation
  source_projects: "Tools: Python, FastAPI, LangGraph, ngspice, schemdraw, LaTeX, Tesseract, FreeCAD. Source project: LAB_Expert."
  status: "portfolio skill; adapt and validate per project"
---

# Engineering Lab Report Generation & Verification

## Purpose
Automate the preparation and checking of technical laboratory reports while preserving traceability to measurements, simulations, and references.

## Use when
A student or engineering team needs repeatable report structure, circuit diagrams, simulation-backed discussion, or PDF verification.

## Inputs
Experiment brief, measured data, circuit topology, required format, source references, and available simulation tools.

## Workflow
1. Extract the rubric and required sections before drafting.
2. Separate supplied measurements from calculated values and simulated results.
3. Build the circuit model/netlist and verify expected operating conditions.
4. Generate diagrams and plots from reproducible source files.
5. Draft each section with explicit links to evidence and uncertainty.
6. Run structural, numerical, reference, and formatting validators.
7. Render the PDF and inspect tables, figures, equations, and page breaks.
8. Preserve input data, generated artifacts, and a verification summary.

## Deliverables
Report draft, diagrams, calculation/simulation files, validation log, and final PDF build instructions.

## Validation
Recalculate key values independently, compare simulation against measurements, check units, and verify every reference.

## Guardrails
Never invent measurements, experimental outcomes, or citations. Label simulated values clearly and require human review before submission.

## Source project
LAB_Expert.
