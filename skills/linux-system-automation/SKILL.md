---
name: linux-system-automation
description: Design observable Linux automation for services, processes, files, network configuration, and remote administration with explicit access controls.
metadata:
  author: Bayazid Habib Siddikee
  category: Systems / Linux
  source_projects: "Tools: Arch/Debian, Bash, Python, systemd, FastAPI, WebSocket, Docker, Tailscale. Source projects: Marin_OS, Web-Cockpit, CyberPaper, Marin_OS-Uncensored."
  status: "portfolio skill; adapt and validate per project"
---

# Linux System Automation & Remote Operations

## Purpose
Automate routine Linux administration while keeping changes auditable, reversible, and restricted to the intended host.

## Use when
Building a service monitor, remote dashboard, shell automation, desktop workflow, or system maintenance tool.

## Inputs
Target distribution, service inventory, user privileges, network topology, recovery access, and operational objectives.

## Workflow
1. Inventory services, processes, files, and configuration sources.
2. Separate read-only diagnostics from mutating operations.
3. Use systemd units and health checks with bounded restart policies.
4. Require authentication and authorization for remote actions.
5. Add dry-run and explicit confirmation for network, firewall, package, or destructive changes.
6. Log actor, operation, result, and timestamp while redacting secrets.
7. Provide rollback and local recovery instructions before remote network changes.
8. Test service failure, lost connectivity, permission denial, and reboot persistence.

## Deliverables
Automation scripts, service definitions, admin interface, threat model, and recovery runbook.

## Validation
Verify least privilege, audit logs, restart behavior, rollback, and failure-safe defaults.

## Guardrails
Never ship sample credentials as real credentials. Avoid unrestricted remote shells. Do not run privileged actions without a clear authorization boundary.

## Source projects
Marin_OS, Web-Cockpit, CyberPaper, Marin_OS-Uncensored.
