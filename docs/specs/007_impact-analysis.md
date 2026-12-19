# Spec 007: impact-analysis

> Status: Draft · Implements: [BR-030], [BR-031], [BR-032], [BR-053], [NFR-005] · Decisions: [ADR-0004], [ADR-0007]
> Repos: arch-api, arch-web · Last reviewed: 2026-12-19

## Summary

For a change request (CR) on a node, this view shows everything along the chain that it could
affect, and who owns it [S-001].

Built so far (hub issue #24, job 010, CliXiD/arch-api#11 and CliXiD/arch-web#8): -01 to -05 and -07,
the API below and the `/impact/:env/:id` view. Still open: export with a CR reference (-06) and
lifecycle/criticality (-08, hub issue #25).

## Behaviour

- **SPEC-impact-analysis-01** The impact of a CR on node X in environment E has two parts. **Upstream (impacted)** is every node that reaches X by following edges forward, transitively: the things that call, depend on, run on, store data in or route via X. **Downstream (dependencies)** is every node X reaches by following edges forward, transitively. `owned_by` edges are never traversed. Cycles are handled, and each node appears once, at its shortest distance. [BR-030]
- **SPEC-impact-analysis-02** `/impact/{env}/{id}` shows X highlighted, with the upstream and downstream subgraphs drawn in different colours, and the rest of the landscape hidden. Each node is labelled with its distance from X. [BR-030]
- **SPEC-impact-analysis-03** Next to the graph, a list groups the impacted nodes by owner team, with counts per team, each node's distance and the edge path that links it to X. The upstream list comes first, because it holds the teams that must be told about the CR. [BR-030]
- **SPEC-impact-analysis-04** The environment can be switched, and the analysis re-runs for the node with the same id in that environment. If there is no such node, the view says so. [BR-030]
- **SPEC-impact-analysis-05** A maximum depth (1–10 or unlimited, default unlimited) and edge-type checkboxes limit the traversal. (Should.) [BR-031]
- **SPEC-impact-analysis-06** The analysis can be given a CR reference (free text or a Jira key), and exported as Markdown or PDF, including the CR reference, the date, the analyst, the filters and the team-grouped lists. A Markdown export is enough for the MVP; PDF comes from the browser's print styles. (Could.) [BR-032]
- **SPEC-impact-analysis-07** An analysis with no upstream nodes says "Nothing depends on <name> in <env>". [BR-030]
- **SPEC-impact-analysis-08** Each node in the result carries its `lifecycle` and `criticality` ([SPEC-model-11]), `null` when not set, and the view shows a criticality badge ("Not set" when null). Nodes with `lifecycle: retired` are drawn dimmed with a "Retired" label; the traversal doesn't change. (Hub issue #25.) [BR-053]

## Interfaces

**`GET /api/v1/impact/{environment}/{id}`** (operation `get-impact`, `arch-api:internal/httpapi/routes_impact.go`).
Bearer auth, minimum role viewer. Query parameters, all optional:

| name | values | default | invalid |
|---|---|---|---|
| `direction` | `up`, `down`, `both` | `both` | `422` at `query.direction` |
| `max_depth` | integer 1–10 | absent = unlimited | `0`, `11`, non-integer → `422` at `query.max_depth` |
| `edge_types` | edge type ids, comma-separated in one parameter (`edge_types=calls,runs_on`) | every type except `owned_by` | unknown id → `422` at `query.edge_types`; `owned_by` is accepted and ignored |

`200` body:

```json
{
  "root": { "environment": "prod", "id": "orders-api", "kind": "application", "type": "service", "name": "Orders API", "owner": "orders", "tags": [] },
  "upstream":   [ { "node": { "id": "web-shop", "kind": "application", "type": "service", "name": "Web shop", "owner": "shop", "tags": [] }, "distance": 1, "via": ["<edge uid>"] } ],
  "downstream": [ { "node": { "id": "orders-db", "...": "..." }, "distance": 1, "via": ["<edge uid>"] } ],
  "edges": [ { "uid": "<uuid>", "type": "calls", "from": "web-shop", "to": "orders-api" } ],
  "by_team": { "orders": { "upstream": 0, "downstream": 1 }, "shop": { "upstream": 1, "downstream": 0 } }
}
```

- **Nodes** use the compact form of `GET /graph` (`id`, `kind`, `type`, `name`, `owner`, `tags`); `root` adds `environment`. No node or edge attributes and no descriptions are returned ([NFR-001]).
- **Followed edges** are edges in the node's environment whose type is in the effective set (`edge_types` or the default, minus `owned_by`). `upstream` holds every node other than X that reaches X along followed edges `from` → `to`; `downstream` every node X reaches. `distance` is the shortest path length. The root never appears in either list; a node on a cycle with X appears once in each.
- **`direction=up`** returns `downstream: []`, **`down`** returns `upstream: []`; both keys are always present. **`max_depth`** drops nodes farther than it.
- **Order:** each list by `(distance, node.id)`. **`via`** is one shortest path of edge uids (length = distance), chosen deterministically by the smallest `(neighbour id, edge type)`: upstream paths read from the node to X, downstream paths from X to the node.
- **`edges`** holds every followed edge whose two ends are both in `{X} ∪ upstream` or both in `{X} ∪ downstream` (only the sides returned), once each, ordered by `(type, from, to)`: the full subgraph of each side, not only the `via` edges (confirmed by the product owner, 2026-12-19).
- **`by_team`** counts each owner team's returned nodes per side, after all filters; `{}` when both lists are empty.
- **Errors** (RFC 9457): `401`, `403`, `413`, `503` as on every route; `404 /problems/not-found` ("node not found") for an unknown node or an unknown environment; `422 /problems/validation` with one `errors[]` entry per bad parameter, fixed messages that never echo the value. A bad `direction` is reported before unknown `edge_types` are checked.
- **Implementation:** recursive CTEs in `arch-api:internal/db/queries/impact.sql` ([ADR-0004]). Each level adds only nodes not yet visited and the walk stops at the first empty level, so it ends on cycles and stays bounded by the node count.

**Screen `/impact/:env/:id`** (`arch-web:src/impact/`). React Flow canvas laid out by ELK.js in a web worker ([ADR-0007]), with the team-grouped lists as the accessible alternative ([NFR-006]).

- Controls: environment (from `GET /environments`), maximum depth (1–10 or unlimited), edge-type checkboxes (from `GET /types`, without `owned_by`; the last checked box is disabled so the selection can't be empty). Depth and edge types live in component state, so switching environment keeps them. With every edge type checked, `edge_types` is omitted.
- States: "Loading impact…"; "Couldn't load the impact analysis" with "Try again"; a `404` on first load shows "Node not found" and a "Back to home" link to `/`; a `404` after switching environment shows "<id> doesn't exist in <env>" with the controls still usable; no upstream nodes shows "Nothing depends on <name> in <env>"; an empty downstream list shows only its heading.

## Data

- None owned. Saved analyses are not in the MVP; a change request's frozen impact snapshot is owned by spec 010 ([SPEC-change-management-04]).

## Non-functional

- [NFR-005]: an impact query on the 2,000-node / 10,000-edge graph returns in under 2 s with no depth limit; the target is under 500 ms. As built it took about 54 ms over HTTP (job 010); the integration-tagged test asserts the 2 s limit.
- [G-01]: from opening a node to an exported report takes under 1 minute.

## Open questions

- None.
