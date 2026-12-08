# Engineering remediation and independent acceptance

Version: 0.1.0  
Status: draft pilot (manual, no verified cross-agent execution).

## Objective

Resolve one bounded engineering finding on an existing pull request, obtain independent acceptance of the exact candidate, and retain a recoverable handoff. No new orchestrator or execution authority is introduced.

## Upstream contracts

Reuse the [Skills playbook](https://github.com/Shards-foundation/shards-skills/blob/bf679bfb59b53e98668de1303561bed34131a2ad/docs/playbook.md) and [operating ledger](https://github.com/Shards-foundation/shards-skills/blob/bf679bfb59b53e98668de1303561bed34131a2ad/docs/operating-loop.md) as the procedural reference inspected for this draft. The execution host must check current upstream instructions, record the actual selected revisions and verify compatibility before use.

Use the [MCP gateway documentation](https://github.com/Shards-foundation/Shards-MCP/blob/2eab980b9066daf25bd160cc69f68bf607a0af16/README.md) to distinguish the Python gateway from the separate Cloudflare Edge service. Discover actual tools and scopes for the selected endpoint; source documentation is not proof of deployed capabilities. If no compatible shared checkpoint store is available, record a sanitised manual handoff and mark the MCP integration criterion blocked.

## Inputs and roles

Required inputs: repository, existing PR, baseline full SHA, finding IDs, task ID, permitted paths and non-protected effects, acceptance criteria, deadline, attempt budget and approved evidence location.

The operator supplies scope and any authorisation for a distinct subsequent protected operation; no protected action is part of this pilot. The coordinator establishes the task and routes work. The implementer produces the candidate and test evidence. The independent reviewer uses a separately authenticated identity and evaluates the candidate, not the implementer's narrative. One person or agent may coordinate and implement, but cannot satisfy independent acceptance of its own work.

## Execution sequence

| Stage | Action | Required observation |
| --- | --- | --- |
| Observe | Read live PR, head, findings, checks and permissions | Full baseline SHA and source references |
| Contract | Record scope, immutable criterion IDs and the required-check set from host-enforced policy plus the original operator-approved task contract using the existing task-contract procedure; no implementer reclassification. Reserve the PR and finding for one task in the existing trusted task store; retain or renew the reservation through implementation and remediation and record its validity or expiry evidence; HOLD if it is lost. Do not route concurrently | Task record, required-check set, exclusive reservation with validity evidence and finite deadline/attempt budget |
| Implement | Verify the exclusive reservation immediately before every mutation, including remediation and retry; HOLD if it is unverified. Route the smallest authorised fix; reproduce defects and add regression coverage where applicable. Run PR-controlled code only in an enforced isolated, least-privilege, secret-free environment; HOLD if none is available | Candidate SHA, changed paths, commands and per-check exit codes |
| Checkpoint | Record the current state and next action in an authorised evidence store. After an interrupted or ambiguous mutation, reconcile the task ID and live PR state and re-verify the reservation before repeating any mutation | Retrievable record ID, revision and actor |
| Review | Route candidate to a distinct reviewer; inspect actual diff and required checks bound to the exact candidate SHA | Authenticated reviewer identity, exact candidate SHA, required-check results, findings and decision |
| Decide | Reconcile evidence and compare the live PR head with the reviewed candidate SHA. If they differ, invalidate the review and required-check evidence, re-run affected required checks on the new head, and re-review before approval; otherwise remediate or stop | APPROVE, CHANGE, HOLD or DENY with rationale and reconciled head SHA |
| Close | Verify the agreed terminal state and retain the record | Final SHA, evidence references and unresolved blockers |

For the initial pilot, stop after the recorded terminal readiness decision and evidence closure, then report readiness. Before reporting readiness, compare the live PR head with the reviewed candidate SHA; if they differ, invalidate the review and required-check evidence, re-run affected required checks on the new head, and re-review. Every merge, release, deployment or other protected effect is outside the pilot, even if separately authorised; any such authorisation applies only to a distinct subsequent operation, not to this pilot. An approval recommendation is not a merge authorisation.

## Acceptance

| ID | Criterion |
| --- | --- |
| C1 | Baseline and candidate SHAs, scope, finding and role identities are recorded and independently retrievable. |
| C2 | The required-check set recorded in the task contract comes from host-enforced policy plus the original operator-approved task contract; host-enforced policy is authoritative and the implementer cannot add, remove or reclassify a required check. Every required check, including static checks, is recorded against and passes for the reviewed candidate SHA with actual exit results; a failing required check is HOLD. Static-only changes have appropriate static checks and an explicit runtime-not-applicable disposition. After any head change, affected required checks are re-run on the new head before approval. Only a check that host-enforced policy does not require may be excepted, and only with operator approval and recorded rationale. Host gates are never overridden. |
| C3 | A separate authenticated reviewer evaluates the exact candidate; automated bot comments alone do not satisfy the independent-agent gate. |
| C4 | A second actor retrieves the shared checkpoint and reconciles it against live state; an MCP handoff claim requires an actual authenticated gateway receipt and retrieval. |
| C5 | The terminal decision records open findings and any protected-action authority separately. No protected action occurs within the pilot; any separately authorised protected action is a distinct subsequent operation. |

Use the existing upstream ledger schema for actual observations rather than introducing a competing event format. Record timestamps, observer identities, revisions, resource and evidence references. Publish only authorised, sanitised evidence.

## Failure and stop conditions

- Missing authority, identity, capability or evidence: HOLD with a precise blocker.
- No enforced isolated, least-privilege, secret-free environment for PR-controlled code: HOLD.
- A required check fails or cannot be bound to the reviewed candidate SHA: HOLD.
- No exclusive task reservation or reconciliation mechanism, or the reservation is lost, expired or unverifiable before a mutation: HOLD; do not route, repeat or remediate.
- Material review finding: CHANGE, with a bounded remediation attempt, fresh affected checks on the new candidate, and fresh candidate review.
- Denied authority or explicit rejection of the objective: DENY and stop.
- Candidate SHA changes: invalidate affected review and required-check evidence; re-run affected required checks on the new head and re-review before approval.
- A requested merge, release, deployment or other protected effect: stop; it is outside the pilot and requires a distinct subsequent operation.
- Deadline or attempt budget exhausted: stop and preserve the last verified checkpoint.
- No actual cross-agent checkpoint retrieval: C4 remains unverified or blocked.

No synthetic receipt, example or Markdown file satisfies these gates. See the [pilot checklist](pilot-checklist.md) for the first real trial.
