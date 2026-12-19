# ADR-0017: Change management behind a provider interface; in-app CAB first

- Status: Proposed
- Date: 2026-12-19
- Deciders: grill session with khajonpot
- Relates to: [BR-050], [BR-051], [BR-052], [BR-030]

## Context

Architecture E2E is meant to be installed and configured by other organisations, each with its own
IT service management (ITSM) tool. Some will run change approval in Jira or ServiceNow; others have
nothing and want the tool to run its Change Advisory Board (CAB) itself. The first release needs a
working CAB now ([BR-050], [BR-051]); external ITSM tools come later ([BR-052]). Whatever runs the
approval, the impact of a change is computed by this tool ([BR-030], [SPEC-impact-analysis-01]).
Source: product decisions in /grill-issue on 2026-12-19 (hub issues #24–#28).

## Options considered

1. **In-app CAB only** — simplest, but every installation with Jira or ServiceNow would run two
   processes, and adding one later would reshape the data.
2. **External ITSM only; the tool computes impact** — no CAB for installations without an ITSM tool.
3. **In-app CAB behind a `ChangeProvider` interface, with compiled-in adapters chosen per
   installation** — one canonical change request model; the in-app CAB is the first provider.
4. **Out-of-process plugins (gRPC à la go-plugin, or Go's `plugin` package)** — most flexible, but
   more moving parts to build, deploy and secure; Go's `plugin` package is fragile across builds.

## Decision

Option 3. `arch-api` owns one canonical change request (CR) and its state machine
(`draft → submitted → approved | rejected`, `approved → implemented | failed → closed`, `cancelled`),
and reaches its approval workflow through a `ChangeProvider` interface. The first release ships one
implementation, `internal` (the in-app CAB, [SPEC-change-management-01]), and no configuration
switch. Every CR carries `provider`, `external_ref` and `external_url` from the start, so a future
provider is an additive change. The impact engine stays in the core whatever the provider. When an
external provider is configured later, the in-app decision and transition endpoints answer
`409 /problems/managed-externally` with a link to the external record.

## Consequences

- Adding Jira or ServiceNow means a new adapter in `arch-api`, a configuration value, and the
  matching `arch-deploy` values and `.env.example` change; no schema rename or drop.
- The in-app CAB must not leak into the core: approval rules live behind the interface.
- Option 4 stays open if installations need adapters the project can't ship itself.
- Spec 010 ([SPEC-change-management-01] onward) describes the in-app CAB; this ADR moves to
  Accepted when hub issue #26 merges.
