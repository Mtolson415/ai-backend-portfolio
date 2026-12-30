# G-AB · Architecture readiness

**Revision 1 · 2026-12-30 · Open**  
Michael Tolson owns the scope. The coordinator maintains this register. Reviewers and deadlines remain unassigned. [Hephaestus recovery procedure](https://github.com/Mtolson415/Hephaestus/blob/d54cacc4c678818cf758ea27192a28f078f3f306/recovery/README.md) applies before handoff.

D-01 · Adopt Hephaestus for planning by owner request. Preserve the [complete baseline](https://github.com/Mtolson415/ai-backend-portfolio/blob/69a9b9bcf4dfadaf8ba9917e2327eab962720559/docs/MASTER-GOAL.md) and [repository workflows](REPOSITORY-LOOPS.md). The [roadmap](ROADMAP.md) resolves the scope conflict. The component backlog follows platform design. The [181-project catalog](research/2026-11-11/ANALYSIS.md) and [synthetic tests](VERIFICATION.md) support assessment only. [Proxmox placement](PROXMOX-ARCHITECTURE.md) remains proposed. Keep the [threat model](SECURITY.md) in scope.

## Work tree

Each issue is a child of G-AB. Proceed in order. Each row requires its own review before the next stage. All PR, reviewer, execution and release evidence is outstanding.

### [AB-01 · Reconcile requirements and inventory deployment constraints](https://github.com/Mtolson415/ai-backend-portfolio/issues/1)

Compare all 15 domains, workflow rules and 11 success scenarios against the owner’s record. Record provenance, conflicts and unknowns in docs/assessment.md. Keep private inventory outside Git. Publish only synthetic capacity ranges or explicit unknowns. Reject any dropped scenario or assumed budget.

### [AB-02 · Compare upstream delivery workflows](https://github.com/Mtolson415/ai-backend-portfolio/issues/2)

After AB-01, compare at least two maintained approaches for every workflow in MASTER-GOAL lines 41–57 in docs/workflow-research.md. Cite upstream versions, licenses, failures, switching cost and offline behavior. Explain each adoption or rejection. Catalog counts alone cannot pass.

### [AB-03 · Specify platform contracts and recovery](https://github.com/Mtolson415/ai-backend-portfolio/issues/3)

After AB-02, cover deliverables 3–9 in docs/platform-contracts.md. Trace a synthetic task through admission, routing, scoped tools, review and development deployment. Document denial on stale leases, unauthorized publication, exhausted budgets and missing production approval. Include restore and rollback criteria.

### [AB-04 · Review architecture readiness and sequence implementation](https://github.com/Mtolson415/ai-backend-portfolio/issues/4)

After AB-03, map all 11 success scenarios to owner, dependencies, executable test plan and evidence destination in docs/delivery-plan.md. Reconcile all ten deliverables. Require independent review at the candidate SHA. Leave runtime acceptance open until demonstrated.

## Requirements and acceptance examples

AB-01 inventories every row. AB-02 compares alternatives. AB-03 specifies the contracts below. AB-04 checks every row against the [delivery scenarios](https://github.com/Mtolson415/ai-backend-portfolio/blob/69a9b9bcf4dfadaf8ba9917e2327eab962720559/docs/MASTER-GOAL.md#L82-L94). These examples supplement the linked requirements. All tests are proposed.

| ID | Baseline | Review example |
|---|---|---|
| R23 | [Command center](https://github.com/Mtolson415/ai-backend-portfolio/blob/69a9b9bcf4dfadaf8ba9917e2327eab962720559/docs/MASTER-GOAL.md#L23) | Show a blocked run and its reason after reconnect |
| R24 | [Agent management](https://github.com/Mtolson415/ai-backend-portfolio/blob/69a9b9bcf4dfadaf8ba9917e2327eab962720559/docs/MASTER-GOAL.md#L24) | Rollback restores the approved agent version |
| R25 | [Durable work](https://github.com/Mtolson415/ai-backend-portfolio/blob/69a9b9bcf4dfadaf8ba9917e2327eab962720559/docs/MASTER-GOAL.md#L25) | Restart after a claim produces one commit |
| R26 | [Skills](https://github.com/Mtolson415/ai-backend-portfolio/blob/69a9b9bcf4dfadaf8ba9917e2327eab962720559/docs/MASTER-GOAL.md#L26) | Reject an unapproved skill revision |
| R27 | [Hooks](https://github.com/Mtolson415/ai-backend-portfolio/blob/69a9b9bcf4dfadaf8ba9917e2327eab962720559/docs/MASTER-GOAL.md#L27) | Retry an event without repeating its side effect |
| R28 | [MCP and tools](https://github.com/Mtolson415/ai-backend-portfolio/blob/69a9b9bcf4dfadaf8ba9917e2327eab962720559/docs/MASTER-GOAL.md#L28) | Deny a tool outside its assigned scope |
| R29 | [Project workspaces](https://github.com/Mtolson415/ai-backend-portfolio/blob/69a9b9bcf4dfadaf8ba9917e2327eab962720559/docs/MASTER-GOAL.md#L29) | Reject cross-project file access |
| R30 | [Knowledge and memory](https://github.com/Mtolson415/ai-backend-portfolio/blob/69a9b9bcf4dfadaf8ba9917e2327eab962720559/docs/MASTER-GOAL.md#L30) | Revoked documents disappear from results and citations |
| R31 | [Model routing](https://github.com/Mtolson415/ai-backend-portfolio/blob/69a9b9bcf4dfadaf8ba9917e2327eab962720559/docs/MASTER-GOAL.md#L31) | Block cloud fallback without budget or data permission |
| R32 | [Engineering delivery](https://github.com/Mtolson415/ai-backend-portfolio/blob/69a9b9bcf4dfadaf8ba9917e2327eab962720559/docs/MASTER-GOAL.md#L32) | Stage a development release and stop before production |
| R33 | [Repository management](https://github.com/Mtolson415/ai-backend-portfolio/blob/69a9b9bcf4dfadaf8ba9917e2327eab962720559/docs/MASTER-GOAL.md#L33) | Reject a private artifact in a public push |
| R34 | [Governance](https://github.com/Mtolson415/ai-backend-portfolio/blob/69a9b9bcf4dfadaf8ba9917e2327eab962720559/docs/MASTER-GOAL.md#L34) | Record the actor and reason for a denied action |
| R35 | [Evaluation and improvement](https://github.com/Mtolson415/ai-backend-portfolio/blob/69a9b9bcf4dfadaf8ba9917e2327eab962720559/docs/MASTER-GOAL.md#L35) | Prevent a faster model from passing a security regression |
| R36 | [Operations](https://github.com/Mtolson415/ai-backend-portfolio/blob/69a9b9bcf4dfadaf8ba9917e2327eab962720559/docs/MASTER-GOAL.md#L36) | Restore a disposable queue and reconcile unfinished work |
| R37 | [Public evidence](https://github.com/Mtolson415/ai-backend-portfolio/blob/69a9b9bcf4dfadaf8ba9917e2327eab962720559/docs/MASTER-GOAL.md#L37) | Reproduce the demo using synthetic inputs alone |

## Recovery and review

Before planning or resuming, compare the entire source set with the owner-held trusted revision. Start with the following public comparison from the repository root.

```sh
git diff 69a9b9bcf4dfadaf8ba9917e2327eab962720559 HEAD -- docs/MASTER-GOAL.md docs/REPOSITORY-LOOPS.md docs/ROADMAP.md docs/SECURITY.md docs/VERIFICATION.md tests tools .github/workflows
python3 tools/verify_catalog.py
python3 tools/review_public_content.py
```

Check for removed, split or weakened obligations and lost tests. Record revisions, rationale and affected descendants. Invalidate affected evidence and reopen parent review. Block affected work until the owner resolves discrepancies. Private history and operational inventory have yet to be reconciled. Keep them outside this repository.

Architecture acceptance requires coverage of 15 domains, all workflow rules, ten deliverables and eleven scenarios. Require independent review of the exact commit. Track correctness, security and privacy separately. Resolve spend, latency, capacity and recovery thresholds before runtime acceptance. No score offsets a failed mandatory check.

For implementation, follow the [Definition of Done](https://github.com/Mtolson415/Hephaestus/blob/d54cacc4c678818cf758ea27192a28f078f3f306/docs/definition-of-done.md). Record failing then passing tests, runtime integration, regression results, reviewer, PR and release against each requirement. Recalculate parent status before issue closure. No worker enrollment or deployment is implied.
