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
| Contract | Record scope, immutable criterion IDs and the original operator-approved task contract using the existing task-contract procedure; record the C2 mandatory check set R derived under the C2 rule, with no implementer reclassification. Reserve the PR and finding for one task in the existing trusted task store; retain or renew the reservation through implementation and remediation and record its validity or expiry evidence; HOLD if it is lost. Do not route concurrently | Task record, C2 mandatory check set R, exclusive reservation with validity evidence and finite deadline/attempt budget |
| Implement | Verify the exclusive reservation immediately before every mutation, including remediation and retry; HOLD if it is unverified. Route the smallest authorised fix and produce the evidence required by C2 on the candidate SHA. Run PR-controlled code only in an enforced isolated, least-privilege, secret-free environment; HOLD if none is available | Candidate SHA, changed paths, commands and C2 evidence |
| Checkpoint | Record the current state and next action in an authorised evidence store. After an interrupted or ambiguous mutation, reconcile the task ID and live PR state and re-verify the reservation before repeating any mutation | Retrievable record ID, revision and actor |
| Review | Route candidate to a distinct reviewer; inspect the actual diff and confirm C2 evidence on the exact candidate SHA | Authenticated reviewer identity, exact candidate SHA, C2 evidence, findings and decision |
| Decide | Reconcile evidence and C2 status against the live PR head. If the live head differs from the reviewed candidate SHA, invalidate prior acceptance, review and old-SHA check evidence; require complete C2 evidence on the new head and fresh independent review before approval. Otherwise remediate or stop | APPROVE, CHANGE, HOLD or DENY with rationale, C2 status and reconciled head SHA |
| Close | Verify the agreed terminal state and C2 closure; retain the record | Final SHA, C2 evidence references and unresolved blockers |

For the initial pilot, stop after the recorded terminal readiness decision and evidence closure, then report readiness. Before reporting readiness, compare the live PR head with the reviewed candidate SHA. If they differ, invalidate prior acceptance, review and old-SHA check evidence; require complete C2 evidence on the new head and fresh independent review. Every merge, release, deployment or other protected effect is outside the pilot, even if separately authorised; any such authorisation applies only to a distinct subsequent operation, not to this pilot. An approval recommendation is not a merge authorisation.

## Acceptance

| ID | Criterion |
| --- | --- |
| C1 | Baseline and candidate SHAs, scope, finding and role identities are recorded and independently retrievable. |
| C2 | Satisfies the mandatory check rule defined in [C2 mandatory check rule](#c2-mandatory-check-rule). |
| C3 | A separate authenticated reviewer evaluates the exact candidate; automated bot comments alone do not satisfy the independent-agent gate. |
| C4 | A second actor retrieves the shared checkpoint and reconciles it against live state; an MCP handoff claim requires an actual authenticated gateway receipt and retrieval. |
| C5 | The terminal decision records open findings and any protected-action authority separately. No protected action occurs within the pilot; any separately authorised protected action is a distinct subsequent operation. |

### C2 mandatory check rule

Define the mandatory check set **R** as the union of:

- checks enforced by the host;
- checks in the original operator-approved task contract; and
- applicable engineering verification: relevant regression and integration tests for code changes, and appropriate static checks for static-only changes.

R applies even when the host-enforced and task-contract lists are empty. Before approval, every check in R must have actual run/exit results or an authoritative check record showing PASS on the exact reviewed candidate SHA. Any genuinely inapplicable regression or integration coverage must be explicitly justified. If applicability is unknown or required evidence is unavailable, HOLD.

On any head change, prior acceptance, review and old-SHA check evidence are invalid. Complete R must pass on the new SHA before fresh independent review and approval; rerunning only checks affected by the change is insufficient.

No check in R may be waived or reclassified retrospectively in the same task, including a contract-only check or an applicable engineering check. Only genuinely optional checks outside R may have a documented operator-approved exception with rationale. Host gates are never overridden, and missing or failed mandatory evidence is never converted to PASS.

Changed acceptance terms require the original contract and history to be preserved and a new linked task under the upstream Skills procedure; they are not a retrospective waiver.

Use the existing upstream ledger schema for actual observations rather than introducing a competing event format. Record timestamps, observer identities, revisions, resource and evidence references. Publish only authorised, sanitised evidence.

## Static logic walkthrough

This is a reasoning check of the C2 rule, not a runtime test.

| Case | Inputs | Expected |
| --- | --- | --- |
| Old-SHA evidence after a head change | Head changes; check A passes on the new SHA; check B has a PASS only on the old SHA | HOLD: old-SHA evidence for B is invalid; complete R must pass on the new SHA |
| Empty host and contract lists for a code change | Host and contract lists are empty; the change is code; no relevant regression or integration results exist | HOLD: R still includes applicable engineering verification; empty host and contract lists do not empty R |
| Operator requests an exception for a failed contract check | A check in R fails; the operator requests an exception | HOLD: a mandatory check in R cannot be waived or reclassified retrospectively; only optional checks outside R may have a documented exception |
| Final live HEAD differs | The live head differs from the reviewed candidate SHA at readiness | HOLD and revalidate: prior acceptance, review and old-SHA check evidence are invalid |
| Complete mandatory evidence on the current SHA | Every check in R passes on the reviewed SHA; the live head matches | Eligible for fresh independent acceptance, not automatic approval |

## Failure and stop conditions

- Missing authority, identity, capability or evidence: HOLD with a precise blocker.
- No enforced isolated, least-privilege, secret-free environment for PR-controlled code: HOLD.
- C2 is not satisfied on the exact reviewed candidate SHA, or applicability or evidence is unknown or unavailable: HOLD.
- A check in R fails, is unavailable, or would be waived or reclassified retrospectively: HOLD; only genuinely optional checks outside R may have a documented operator-approved exception.
- No exclusive task reservation or reconciliation mechanism, or the reservation is lost, expired or unverifiable before a mutation: HOLD; do not route, repeat or remediate.
- Material review finding: CHANGE, with a bounded remediation attempt, complete C2 evidence on the new candidate, and fresh candidate review.
- Denied authority or explicit rejection of the objective: DENY and stop.
- Head change: invalidate prior acceptance, review and old-SHA check evidence; require complete C2 evidence on the new head and fresh independent review before approval.
- Changed acceptance terms proposed without preserved original contract and history and a new linked task under the upstream Skills procedure: HOLD.
- A requested merge, release, deployment or other protected effect: stop; it is outside the pilot and requires a distinct subsequent operation.
- Deadline or attempt budget exhausted: stop and preserve the last verified checkpoint.
- No actual cross-agent checkpoint retrieval: C4 remains unverified or blocked.

No synthetic receipt, example or Markdown file satisfies these gates. See the [pilot checklist](pilot-checklist.md) for the first real trial.
