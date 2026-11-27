---
name: multi-agent-research-debate
description: Orchestrate specialist agents that examine a question from different perspectives, retrieve evidence, preserve transcripts, and export structured research artifacts.
metadata:
  author: Bayazid Habib Siddikee
  category: AI / Research Automation
  source_projects: "Tools: FastAPI, LangChain, FAISS, JSONL, document parsing, multi-agent orchestration. Source projects: AI_Debate, Agentic_AI_BayazidxMarin, freellmapi-x-debate-x-agentic-AI."
  status: "portfolio skill; adapt and validate per project"
---

# Multi-Agent Research & Debate Systems

## Purpose
Build a research workflow where multiple role-specific agents contribute structured arguments and a synthesis step checks claims against retrieved evidence.

## Use when
A task benefits from competing hypotheses, specialist perspectives, debate transcripts, or synthetic research datasets.

## Inputs
Research question, source corpus, agent roles, provider configuration, output schema, and evaluation criteria.

## Workflow
1. Convert the question into a scope, constraints, and evidence standard.
2. Assign distinct roles with non-overlapping responsibilities.
3. Give agents access to the same traceable evidence set or record which sources each used.
4. Require claim/evidence separation and structured output.
5. Run bounded debate rounds with a moderator that identifies unresolved disagreements.
6. Synthesize only claims supported by sources; preserve uncertainty and dissent.
7. Export transcripts and structured datasets with provenance metadata.
8. Evaluate hallucination rate, citation coverage, duplication, and usefulness against a human-reviewed set.

## Deliverables
Agent role prompts, orchestration graph, transcript export, source ledger, and evaluation report.

## Validation
Test contradictory sources, missing evidence, provider outages, and agents that confidently invent citations.

## Guardrails
Agent consensus is not proof. Never fabricate sources or present synthetic debate as expert review.

## Source projects
AI_Debate, Agentic_AI_BayazidxMarin, freellmapi-x-debate-x-agentic-AI.
