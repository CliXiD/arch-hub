DECISION: ACCEPT
RISK: high
SURFACES: ui, security
REPOS: arch-api, arch-web
RESCOPED: no

## Summary
- Accepted as written: the impact query in `arch-api` and the `/impact/:env/:id` page in `arch-web`.
- The issue matches spec 007 ([SPEC-impact-analysis-01] to -05 and -07), [SPEC-model-07] and [ADR-0007]; nothing contradicts the documents.
- Risk is high because impact traversal is on the hub's High risk list: wrong results mislead CR decisions.
- No migration, no auth change, nothing in `arch-deploy`; no question for the author.
- Three small reversible points were settled here and are listed under Why as assumptions.

## Scope

**arch-api** (merges first)
- New `GET /api/v1/impact/{environment}/{id}?direction=up|down|both&max_depth=1..10&edge_types=a,b`, bearer auth, minimum role viewer, registered like the existing model reads.
- Defaults: `direction=both`, no depth limit, every edge type except `owned_by`. `owned_by` is never followed, even when listed in `edge_types`.
- Response exactly as in the issue's Contract: `root`, `upstream[]` and `downstream[]` (each `{ node, distance, via: [edge uid...] }`), `edges[]` (`uid`, `type`, `from`, `to`) and `by_team` (`{ "<team>": { upstream, downstream } }`). Node entries are the compact form without attributes; no `lifecycle` or `criticality` yet.
- Semantics are exactly [SPEC-impact-analysis-01]: transitive, same environment only, cycle-safe, each node once at its shortest distance, the root in neither list. Implemented as recursive CTEs over `edges` with a visited set ([ADR-0004]).
- Errors: `401`, `403`, `404 /problems/not-found` when the node doesn't exist, `422 /problems/validation` for a bad `direction`, a `max_depth` outside 1 to 10, or an unknown edge type.
- Tests for every `[arch-api]` acceptance criterion, including the 2,000-node / 10,000-edge query under 2 s ([NFR-005]).
- `api/openapi.yaml` regenerated with `make openapi`, never hand-edited.

**arch-web**
- `src/api/schema.d.ts` regenerated with `pnpm gen:api` after the API change.
- New route `/impact/:env/:id` for any signed-in user: root highlighted, upstream and downstream in different colours, the rest of the landscape hidden, a distance label on each node. Canvas is React Flow + ELK.js ([ADR-0007]).
- Next to the canvas, the list grouped by owner team with counts per team, each node's distance and its edge path to the root; upstream first. This list is the accessible alternative to the canvas ([NFR-006]).
- Environment switcher that re-runs the analysis for the same id; "<id> doesn't exist in <env>" when it is missing there.
- Maximum depth (1 to 10 or unlimited, default unlimited) and edge-type checkboxes; changing either re-runs the query.
- States with the issue's copy: "Loading impact…", "Couldn't load the impact analysis" with "Try again", "Node not found" with a link back, "Nothing depends on <name> in <env>".
- Testing Library tests for the `[arch-web]` acceptance criteria.

**Left out** (as the issue says): Markdown/PDF export and CR reference ([SPEC-impact-analysis-06]), lifecycle and criticality (#25, [SPEC-impact-analysis-08]), cross-environment traversal, the landscape and app-focus views, and anything in `arch-deploy`.

## Why

The issue repeats spec 007 and its Decisions change nothing in the documents, so there is nothing to ask. The code is ready for it: `arch-api` already has the viewer-gated read routes and the `/problems/not-found` and `/problems/validation` types (`internal/httpapi/routes_model.go`, `api.go`), and `edges` is already indexed on `(environment, from_id)` and `(environment, to_id)` (`migrations/00002_model.sql`), so no migration is expected. `arch-web` has only the sign-in shell behind a catch-all route (`src/App.tsx`) and no React Flow or ELK dependency yet, so the web PR is the larger of the two, but it is one page and the issue already moved export and lifecycle to later issues.

Assumptions taken here (reversible; the spec writer should list them):
1. A `404` on first load shows "Node not found" with a link back to the app's home; a `404` after using the environment switcher shows "<id> doesn't exist in <env>" and keeps the switcher usable.
2. The switcher's options come from `GET /api/v1/environments` and the edge-type checkboxes from `GET /api/v1/types`, without `owned_by`.
3. Colours, layout direction and list column order follow the design system; the builder picks them.

Notes for the spec writer and builder:
- An unknown environment in the path is treated as "node doesn't exist" and returns `404`, as the Contract names only that case for the path.
- `via` is ordered from the node to the root for upstream and from the root to the node for downstream. With several shortest paths, any one of them is acceptable, but the choice must be deterministic so tests are stable.
- `by_team` counts nodes by owner team and must equal the lists after `direction`, `max_depth` and `edge_types` are applied.
- `edges` holds the edges needed to draw the returned subgraph; the response must not carry node or edge attribute values ([NFR-001]).
- `edge_types` and `id` are user input: they reach SQL only as bound parameters, and errors and logs never echo model values.
- If the performance test shows a new index is needed, it is a new additive goose migration, never an edit of an existing one; say so in the PR.
- The gate's checks run without services, so the performance test belongs with the existing database-backed integration tests.

## Questions

None.

## Research

None.
