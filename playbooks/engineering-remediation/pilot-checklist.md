# Pilot checklist

This is a blank checklist for a real trial, not an execution receipt. The coordinator must choose an authorised existing PR with a bounded finding and no competing implementation. Do not alter a licensing decision as a pilot.

- [ ] Record task ID, PR URL, exact baseline SHA, finding, deadline and attempt budget.
- [ ] Reserve the PR and finding for this task in the existing trusted task store; confirm no competing implementation is routed.
- [ ] Confirm permitted paths and effects; record operator and execution identities.
- [ ] Discover the actual endpoint service (Python gateway or Cloudflare Edge), the observed identity and scopes, and the scoped checkpoint/handoff tools.
- [ ] Record selected first-party skills and exact upstream revisions; verify current upstream instructions and compatibility before use.
- [ ] Confirm an enforced isolated, least-privilege, secret-free environment for any PR-controlled code; otherwise HOLD.
- [ ] Capture candidate SHA, diff, relevant commands and exit results.
- [ ] After an interrupted or ambiguous mutation, reconcile the task ID and live PR state before repeating it.
- [ ] Store a sanitised checkpoint and record its authoritative reference.
- [ ] Ask a different authenticated agent to retrieve it and reconcile live state.
- [ ] Obtain exact-SHA independent acceptance or a bounded negative decision.
- [ ] Reconcile C1–C5 and report unmet criteria; stop before merge, release, deployment or any other protected effect.

Report actual evidence locations and status per criterion. If the host cannot retrieve or authenticate a record, mark that criterion blocked rather than filling in a plausible result.
