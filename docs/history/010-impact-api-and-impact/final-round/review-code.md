VERDICT: PASS

## Summary
- arch-api adds `get-impact` as a viewer route with a thin handler. The service reads everything in one read-only RepeatableRead transaction and the traversal is a BFS recursive CTE with bound parameters only. It terminates on cycles and does at most one level per node.
- The `via` choice (smallest neighbour id, then edge type), the per-side `edges`, `by_team`, `owned_by` removal and the 404/422 mapping all match the Contract. Unit, route and integration tests cover them, including the 2,000/10,000 performance case.
- arch-web adds `/impact/:env/:id` as a layout child route, so switching environment keeps the filter state. It has the canvas, the team-grouped list, the controls and the exact state copy. `edge_types` is sent comma-joined and omitted when every type is selected.
- The generated files come from the generators, the READMEs are updated and the commits are one-line Conventional Commits. The checks pass on both repos.

## Findings
None.

## Notes
- The integration tests (`-tags integration`) aren't run by the gate, so the CTE's runtime behaviour on PostgreSQL rests on the builder's report (about 54 ms). A human may want to run them once.
- Spec Assumption 2 (`edges` = followed edges within each side) is a public contract shape and is flagged for the approver.
- arch-api `internal/model/impact.go`: `reached` converts every row through `dbq.ImpactUpstreamRow(r)`. This works because both row types have identical fields, but it is fragile if the two queries diverge.
