# Shards Playbooks

Reusable, evidence-driven operational processes for Shards Inc, Shards Labs and Shards Foundation.

**Status: experimental, manually executed workflow specifications.** This repository does not contain a playbook runner, playbook scheduler, installed playbook integrations, or verified production playbook executions. Existing repository automation is limited to standard GitHub workflows, including scheduled stale-issue management, and Markdown CI.

## Purpose and boundaries

A playbook defines an objective, task sequence, actor responsibilities, evidence requirements and stop conditions. It composes existing capabilities rather than reimplementing them.

| Component | Responsibility |
| --- | --- |
| [Shards Skills](https://github.com/Shards-foundation/shards-skills) | Skill discovery, task contracts, procedural guidance and evidence ledger |
| [Shards MCP](https://github.com/Shards-foundation/Shards-MCP) | Agent identity, messaging, tasks and checkpoints where the selected gateway supports them |
| [Shards Kernel](https://github.com/Shards-foundation/Shards-kernel) | Execution governance where an actual host integration enforces it |
| Playbooks | Objective-specific composition, role assignments and acceptance gates |
| Execution host | Real permissions, tool execution and authoritative observations |

No playbook grants permission, substitutes for host enforcement, or establishes integration compatibility merely by referencing a project.

## Catalogue

| Playbook | Status | Scope |
| --- | --- | --- |
| [Engineering remediation](playbooks/engineering-remediation/README.md) | Draft pilot | Existing repository PR, independent acceptance, bounded handoff |
| [Morning intelligence](playbooks/morning-intelligence/README.md) | Historical concept | Market and news briefing; not operational |

Revenue operations, creative distribution and learning/optimisation are candidate domains, not implemented playbooks.

## How to use

1. Select a playbook for a real, authorised task.
2. Establish the actual host, identity, permissions, baseline and task contract.
3. Read the relevant upstream instructions and selected skills at recorded revisions.
4. Execute bounded steps using available tools and record real evidence in an approved system of record.
5. Stop at the defined gate; report blockers and evidence rather than inventing completion.

There is no package installation or runtime command for this repository. Existing CI lints Markdown only.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). A draft becomes operational only after a real execution record demonstrates its acceptance criteria, including any claimed cross-agent handoff. Do not publish private operational data, secrets or credentials.

[Operational excellence](OPERATIONAL_EXCELLENCE.md) is an aspirational architecture note, not an implementation inventory.

The existing licence file is incomplete; see [PR #7](https://github.com/Shards-foundation/shards-playbooks/pull/7) for the separate proposed repair. Do not assume this change resolves licensing.
