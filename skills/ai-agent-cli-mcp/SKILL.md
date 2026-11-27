---
name: ai-agent-cli-mcp
description: Design terminal-first AI assistants with provider routing, persistent sessions, tool interfaces, MCP discovery, and bounded multi-agent workflows.
metadata:
  author: Bayazid Habib Siddikee
  category: AI / Developer Tools
  source_projects: "Tools: Node.js, Python, OpenAI-compatible APIs, MCP, RAG, shell automation. Source projects: Sword-CLI, Terminallm, Agentic_AI_BayazidxMarin."
  status: "portfolio skill; adapt and validate per project"
---

# AI Agent CLI & MCP Workflows

## Purpose
Build a developer-facing command-line assistant that can reason over a workspace and invoke tools through explicit, inspectable interfaces.

## Use when
Creating a terminal REPL, multi-provider assistant, MCP client, agent team, or command-driven automation layer.

## Inputs
Provider endpoints, model policy, CLI commands, workspace permissions, tool schemas, session persistence needs, and threat model.

## Workflow
1. Separate terminal UX, model routing, conversation state, tool execution, and persistence.
2. Define provider adapters around a common request/streaming interface.
3. Implement a command parser with help, completion, validation, and recoverable errors.
4. Discover MCP servers and validate tool schemas before invocation.
5. Add explicit workspace context and require confirmation for destructive or external actions.
6. Bound agent loops by iteration, token, time, and tool-call budgets.
7. Log tool inputs/outputs with secret redaction and allow session inspection.
8. Test provider failures, malformed tool output, interrupted streams, and unsafe commands.

## Deliverables
CLI command map, provider adapter contract, MCP integration plan, tool permission model, and test checklist.

## Validation
Run offline/mock-provider tests, provider failover tests, tool-schema tests, and permission-boundary tests.

## Guardrails
Never expose API keys in logs. Do not execute model-generated shell commands without a policy gate. Multi-agent output is not independent verification.

## Source projects
Sword-CLI, Terminallm, Agentic_AI_BayazidxMarin.
