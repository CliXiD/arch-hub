ESCALATE

## Summary
- arch-api#11 adds `GET /api/v1/impact/{environment}/{id}` (viewer). The traversal is a breadth-first recursive CTE that keeps a visited set and takes only bound parameters. The service builds `via`, `edges` and `by_team` in Go. `api/openapi.yaml` is regenerated, the change is additive, and there is no migration.
- arch-web#8 adds `/impact/:env/:id`: a React Flow and ELK canvas (the layout runs in a worker), lists grouped by team, the three controls and every state in the spec. `Shell` is now a layout route, and `schema.d.ts` is regenerated.
- Round 1 passes: `GATE: PASS`, and all six reviews say `VERDICT: PASS` with no findings. I re-ran `go test ./internal/model/ ./internal/httpapi/` and `vitest run src/impact` (12 tests), and both pass.
- The work itself is ready to merge. Two rules still need a person: arch-web adds runtime dependencies, which always escalates, and one piece of user-facing copy ("Back to home") has no precedent to cover it.

## Why
The code meets every acceptance criterion, stays inside intake's scope, and follows the spec's Contract and merge order. But arch-web adds `@xyflow/react` and `elkjs`, which bring in `@xyflow/system`, the d3 packages, `zustand` and `react-compiler-runtime`, and a new dependency is on the list that always needs a person, even though [ADR-0007] names these libraries. Spec Assumption 7 also picks new link text, "Back to home", and says no precedent covers it. The product owner already answered Assumption 2 ("send the subgraph"), so that is settled.

## Acceptance criteria
1. [arch-api] Chain test: met. `TestImpact/chain_upstream_of_orders-db` and `/both_sides_of_orders-api…` (build.md) return the exact lists and `via` paths, and `orders-team` is absent. I read `vias()` in `internal/model/impact.go`: upstream picks the edge to the neighbour at distance d−1 with the smallest (id, type) and adds that neighbour's path after it, which matches the Contract.
2. [arch-api] Cycle: met. `TestImpact/cycle` shows `cycle-b` once on each side at distance 1 and the root in neither list. The CTE removes visited nodes at each level (`EXCEPT unnest(w.visited)`) and stops at the first empty level, so it terminates.
3. [arch-api] `owned_by` never followed: met. `followedEdgeTypes` always removes it, and the unit tests and `TestImpact/owned_by_in_edge_types_is_ignored` cover it.
4. [arch-api] Filters: met (`TestImpact/filters`, covering `max_depth`, `edge_types` and `direction`).
5. [arch-api] `by_team` and `edges` invariants: met. The `checkImpact` helper runs on every integration response, including the performance one.
6. [arch-api] 2,000 nodes / 10,000 edges under 2 s: met per build.md (53.6 ms, unlimited, both directions, as `arch_app`). This is integration-tagged, so the gate doesn't run it. I am relying on the builder's run.
7. [arch-api] Errors (404 without echoing the request, 422 per parameter, 401): met. The route tests pass, and I re-ran them.
8. [arch-api] OpenAPI path, operation, security and responses: met. `make openapi-check` passes in the gate, and `edge_types` is declared `explode: false`.
9. [arch-web] Regions, team groups, paths and `toFlow`: met (`ImpactPage.test.tsx`, `flow.test.ts`; I re-ran them, 12 pass).
10. [arch-web] Environment switch, then "<id> doesn't exist in <env>" with the controls kept: met (test).
11. [arch-web] `max_depth`, and `edge_types` as one comma-joined parameter left out when every type is selected: met. This criterion crosses repos, so I checked it myself. `useImpact` sets `querySerializer: { array: { style: "form", explode: false } }`, which matches the API's `explode: false` array parameter, and the test asserts on the literal comma.
12. [arch-web] "Nothing depends on Orders API in prod": met (test).
13. [arch-web] Loading, error with "Try again", and the first-load "Node not found" link: met (tests).
14. [arch-web] `schema.d.ts` regenerated from the sibling arch-api contract: met per build.md and the contract review. Regenerate it if arch-api changes before merge.
15. [arch-web] Existing shell routes still show the placeholder, plus a new test for `/`: met (gate: 43 tests pass).

## Merge order
1. CliXiD/arch-api#11 (additive endpoint; safe to deploy alone).
2. CliXiD/arch-web#8 (calls the new endpoint; deploy after arch-api, and regenerate `src/api/schema.d.ts` if the arch-api contract changes before merge).
3. arch-deploy: no change.

## Docs impact
- `docs/specs/007_impact-analysis.md`, Interfaces:
  - Replace the one-line endpoint with the full contract: parameters and their bounds, `edge_types` comma-separated with `owned_by` ignored, the `root` shape, compact nodes without attributes, `edges` as the followed edges within each returned side (confirmed by the product owner), deterministic `via` and list order, and `by_team` counted after the filters.
  - Errors: 404 for an unknown node or environment, 422 for bad parameters.
  - Note that the view is built (#24), and that export (-06) and lifecycle (-08) are still open.
- `docs/specs/README.md` or the spec's status line: mark spec 007 as partly implemented, if the hub tracks that.
- No BRD or ADR change.

## For the human
The code is ready. Every check and review passed, and the product owner already confirmed that `edges` carries the full subgraph (spec Assumption 2). Two decisions are left for you:

1. **New dependencies in arch-web (CliXiD/arch-web#8, `package.json` and `pnpm-lock.yaml`).** The PR adds `@xyflow/react` ^13.1.0 and `elkjs` ^0.12.2. These bring in `@xyflow/system`, the d3 drag, zoom, selection and transition packages, `zustand` and `react-compiler-runtime`. [ADR-0007] chose React Flow and ELK.js, so the choice of library is settled. Please confirm these versions and the extra packages they pull in are acceptable. The production bundle grows to 690 kB (220 kB gzipped), plus a separate 1.6 MB `elk-worker.min.js` asset that the page loads as a worker. If the nginx config later gets a CSP, it will need `worker-src 'self'`.
2. **Copy "Back to home" (spec Assumption 7, `src/impact/ImpactPage.tsx`).** The issue asks only for "a link back" on the first-load "Node not found" state. The spec picked the link text "Back to home" and says no precedent covers it. Please confirm that wording or give another.

Worth one manual look before or after merge, though neither blocks it:
- Nobody has opened the page in a browser. The ELK worker loading in a real browser, and the layout at narrow and wide widths, have not been seen.
- The PostgreSQL integration tests (`go test -tags integration -count=1 -run 'TestImpact' ./cmd/arch-api/`) were run only by the builder; the gate doesn't run them.

If you approve both points, the PRs can merge in the order above: CliXiD/arch-api#11 first, then CliXiD/arch-web#8.
