# Pilot checklist

This is a blank checklist for a real trial, not an execution receipt. The coordinator must choose an authorised existing PR with a bounded finding and no competing implementation. Do not alter a licensing decision as a pilot.

- [ ] Record task ID, PR URL, exact baseline SHA, finding, deadline and attempt budget.
- [ ] Record the original operator-approved task contract and immutable criterion IDs; record the C2 mandatory check set R derived under the C2 rule; do not add, remove or reclassify required checks.
- [ ] Reserve the PR and finding for this task in the existing trusted task store; retain or renew the reservation and verify it before every mutation, including remediation and retry; confirm no competing implementation is routed; HOLD if it is lost or unverified.
- [ ] Confirm permitted paths and non-protected effects; record operator and execution identities.
- [ ] Discover the actual endpoint service (Python gateway or Cloudflare Edge), the observed identity and scopes, and the scoped checkpoint/handoff tools.
- [ ] Record selected first-party skills and exact upstream revisions; verify current upstream instructions and compatibility before use.
- [ ] Confirm an enforced isolated, least-privilege, secret-free environment for any PR-controlled code; otherwise HOLD.
- [ ] Capture candidate SHA, diff, relevant commands and C2 evidence for every check in R on that exact SHA, including static checks; explicitly justify any genuinely inapplicable regression or integration coverage.
- [ ] On any head change, invalidate prior acceptance, review and old-SHA check evidence; obtain complete C2 evidence on the new head, then fresh independent review before approval.
- [ ] After an interrupted or ambiguous mutation, reconcile the task ID and live PR state and re-verify the reservation before repeating it.
- [ ] Store a sanitised checkpoint and record its authoritative reference.
- [ ] Ask a different authenticated agent to retrieve it and reconcile live state.
- [ ] Obtain exact-SHA independent acceptance or a bounded negative decision.
- [ ] Record the terminal readiness decision and evidence closure; reconcile C1–C5 and report unmet criteria.
- [ ] Compare the final live PR head with the reviewed candidate SHA before reporting readiness; HOLD and revalidate if they differ.
- [ ] Confirm every merge, release, deployment or other protected effect remains outside the pilot, even if separately authorised as a distinct subsequent operation.

Report actual evidence locations and status per criterion. If the host cannot retrieve or authenticate a record, mark that criterion blocked rather than filling in a plausible result.
