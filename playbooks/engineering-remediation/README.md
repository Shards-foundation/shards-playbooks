# Engineering remediation and independent acceptance

Version: 0.1.0  
Status: draft pilot (manual, no verified cross-agent execution).

## Objective

Resolve one bounded engineering finding on an existing pull request, obtain independent acceptance of the exact candidate, and retain a recoverable handoff. No new orchestrator or execution authority is introduced.

## Upstream contracts

Reuse the [Skills playbook](https://github.com/Shards-foundation/shards-skills/blob/bf679bfb59b53e98668de1303561bed34131a2ad/docs/playbook.md) and [operating ledger](https://github.com/Shards-foundation/shards-skills/blob/bf679bfb59b53e98668de1303561bed34131a2ad/docs/operating-loop.md) as the procedural reference inspected for this draft. The execution host must check current upstream instructions, record the actual selected revisions and verify compatibility before use.

Use the [MCP gateway documentation](https://github.com/Shards-foundation/Shards-MCP/blob/2eab980b9066daf25bd160cc69f68bf607a0af16/README.md) to distinguish the Python gateway from the separate Cloudflare Edge service. Discover actual tools and scopes for the selected endpoint; source documentation is not proof of deployed capabilities. If no compatible shared checkpoint store is available, record a sanitised manual handoff and mark the MCP integration criterion blocked.

## Inputs and roles

Required inputs: repository, existing PR, baseline full SHA, finding IDs, task ID, permitted paths/effects, acceptance criteria, deadline, attempt budget and approved evidence location.

The operator supplies scope and protected-action authorisation. The coordinator establishes the task and routes work. The implementer produces the candidate and test evidence. The independent reviewer uses a separately authenticated identity and evaluates the candidate, not the implementer's narrative. One person or agent may coordinate and implement, but cannot satisfy independent acceptance of its own work.

## Execution sequence

| Stage | Action | Required observation |
| --- | --- | --- |
| Observe | Read live PR, head, findings, checks and permissions | Full baseline SHA and source references |
| Contract | Record scope and immutable criterion IDs using the existing task-contract procedure. Reserve the PR and finding for one task in the existing trusted task store before implementation; do not route concurrently | Task record, exclusive reservation and finite deadline/attempt budget |
| Implement | Route the smallest authorised fix; reproduce defects and add regression coverage where applicable. Run PR-controlled code only in an enforced isolated, least-privilege, secret-free environment; HOLD if none is available | Candidate SHA, changed paths, commands and exit codes |
| Checkpoint | Record the current state and next action in an authorised evidence store. After an interrupted or ambiguous mutation, reconcile the task ID and live PR state before repeating any mutation | Retrievable record ID, revision and actor |
| Review | Route candidate to a distinct reviewer; inspect actual diff and required checks | Authenticated reviewer identity, exact candidate SHA, findings and decision |
| Decide | Reconcile evidence and compare the live PR head with the reviewed candidate SHA; if they differ, invalidate the review and return for re-review; otherwise remediate or stop | APPROVE, CHANGE, HOLD or DENY with rationale and reconciled head SHA |
| Close | Verify the agreed terminal state and retain the record | Final SHA, evidence references and unresolved blockers |

For the initial pilot, stop after the terminal readiness decision and evidence closure, then report readiness. Before reporting readiness, compare the live PR head with the reviewed candidate SHA; if they differ, invalidate the review evidence and re-review. A merge, release, deployment or other protected effect is outside the pilot unless separately authorised. An approval recommendation is not a merge authorisation.

## Acceptance

| ID | Criterion |
| --- | --- |
| C1 | Baseline and candidate SHAs, scope, finding and role identities are recorded and independently retrievable. |
| C2 | All applicable required regression and integration checks pass with actual exit results; a failing required check is HOLD. Static-only changes have appropriate static checks and an explicit runtime-not-applicable disposition. Any exception is limited to a genuinely non-required check and is separately documented and operator-approved. Host gates are never overridden. |
| C3 | A separate authenticated reviewer evaluates the exact candidate; automated bot comments alone do not satisfy the independent-agent gate. |
| C4 | A second actor retrieves the shared checkpoint and reconciles it against live state; an MCP handoff claim requires an actual authenticated gateway receipt and retrieval. |
| C5 | The terminal decision records open findings and protected-action authority separately. No unapproved protected action occurs. |

Use the existing upstream ledger schema for actual observations rather than introducing a competing event format. Record timestamps, observer identities, revisions, resource and evidence references. Publish only authorised, sanitised evidence.

## Failure and stop conditions

- Missing authority, identity, capability or evidence: HOLD with a precise blocker.
- No enforced isolated, least-privilege, secret-free environment for PR-controlled code: HOLD.
- No exclusive task reservation or reconciliation mechanism: HOLD; do not route or repeat implementation.
- Material review finding: CHANGE, with a bounded remediation attempt and fresh candidate review.
- Denied authority or explicit rejection of the objective: DENY and stop.
- Candidate SHA changes: invalidate affected review evidence and re-review the new head.
- Deadline or attempt budget exhausted: stop and preserve the last verified checkpoint.
- No actual cross-agent checkpoint retrieval: C4 remains unverified or blocked.

No synthetic receipt, example or Markdown file satisfies these gates. See the [pilot checklist](pilot-checklist.md) for the first real trial.
