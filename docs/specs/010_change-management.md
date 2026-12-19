# Spec 010: change-management

> Status: Draft · Implements: [BR-050], [BR-051], [BR-052], [BR-053], [NFR-002], [NFR-003] · Decisions: [ADR-0017], [ADR-0016]
> Repos: arch-api, arch-web · Last reviewed: 2026-12-19

## Summary

Change requests (CRs) are raised, assessed and approved in the tool: a CR names the nodes it
changes, freezes their impact when submitted, collects the opinion of the impacted owner teams and
the decision of the Change Advisory Board (CAB), and records how the change ended. The in-app CAB
is the first provider behind a provider interface ([ADR-0017]). Built by hub issues #26, #27 and #28.

## Behaviour

- **SPEC-change-management-01** A CR has a title, description, one environment, one or more target nodes in that environment, a planned start and end, an implementation plan, a rollback plan, an optional external reference (free text), its requester, `provider` (`internal`) and `change_type` (`normal`, the only type in the first release). Its display id is `CR-<n>`. [BR-050] [ADR-0017]
- **SPEC-change-management-02** A CR's status moves `draft → submitted → approved | rejected`, then `approved → implemented | failed → closed`; `cancelled` is reachable from `draft`, `submitted` and `approved`. `submitted` and `rejected` CRs can be withdrawn to `draft`. `closed` and `cancelled` are terminal. Any other move fails with `409 /problems/invalid-transition`. [BR-050]
- **SPEC-change-management-03** An editor of a team that owns at least one target, or an admin, can create a CR. The requester, an editor of a target's owner team, or an admin can edit a draft, submit, withdraw, cancel, and mark a CR implemented or failed; the same people or a `cab` member can close it. Every signed-in user can read every CR ([SPEC-identity-access-04]). [BR-050] [BR-040]
- **SPEC-change-management-04** Submitting computes the impact of every target with the defaults of [SPEC-impact-analysis-01] (all edge types except `owned_by`, no depth limit), merges them into one set without the targets themselves, and stores it frozen on the CR with the time it was taken. A target that doesn't exist fails the submit with `422`. Content is locked after submit; editing means withdrawing to `draft`, and resubmitting takes a new snapshot and clears every decision. [BR-050]
- **SPEC-change-management-05** The CR page shows the snapshot as a list grouped by owner team, upstream first, with each node's distance, criticality badge and retired styling ([SPEC-model-11]); a summary counts upstream nodes per criticality (`Critical`, `High`, `Medium`, `Low`, `Not set`) and shows the highest one. No risk score is computed. A link opens the impact view for each target. [BR-050] [BR-053]
- **SPEC-change-management-06** If any node or edge in the CR's environment changed after its snapshot was taken, the CR page says "The model has changed since this CR was submitted. Withdraw and resubmit to refresh the impact." A CR never locks the model; targets are referenced by `(environment, id)` as text, so deleting a node doesn't break a CR. [BR-050]
- **SPEC-change-management-07** On submit, the CR records its required approvers: the CAB, and the owner teams of the targets and of every upstream node in the snapshot, each team once. The requester's own teams, teams that own only retired nodes in the snapshot, and downstream-only teams are not required. With no required team the page says "No other team is impacted; only CAB approval is needed". [BR-051]
- **SPEC-change-management-08** Each required approver decides `approve`, `approve_with_conditions` (at least one condition) or `reject` (a reason is required), in any order. A team's decision is made by any editor whose `teams` contains that team; the CAB's by one user with the realm role `cab` ([SPEC-identity-access-03]). Service accounts can't decide, and the requester can't decide on their own CR. [BR-051]
- **SPEC-change-management-09** The CAB's decision is final. A team's reject is an objection shown to the CAB. A CAB reject makes the CR `rejected`; a CAB approval makes it `approved` even with teams pending or objecting, and then needs a reason. Teams can change their decision until the CAB decides; the CAB's decision can't change, and later decisions fail with `409 /problems/decision-closed`. [BR-051]
- **SPEC-change-management-10** An approved CR lists every condition and who set it. Marking it `implemented` requires acknowledging every condition (recorded, not verified); marking it `failed` requires a note. The CR page shows a timeline of status changes. [BR-050] [BR-051]
- **SPEC-change-management-11** `/changes` lists CRs, newest planned start first, filterable by status, environment and team ("No change requests yet" when empty). `/approvals` lists submitted CRs waiting for the current user's decision ("Nothing waiting for your decision"); its menu entry shows for editors and `cab` members. Actions a user may not perform are hidden. [BR-050] [BR-051]
- **SPEC-change-management-12** Free-text CR fields (description, plans, external reference, conditions, reasons, notes) go through the value checks of [SPEC-model-10]; a match fails with `422 /problems/secret-detected` naming only the field. Every create, update, status change, decision and acknowledgement writes one `change_log` row in the same transaction, entity `change_request` ([SPEC-editing-history-06]). [NFR-002] [NFR-003]

## Interfaces

All under `/api/v1`, bearer auth, RFC 9457 problems; reads need viewer, writes the rules above.

- `POST /change-requests` → `201` draft, `ETag`; `GET /change-requests?status=&environment=&team=&awaiting=me&limit=&cursor=`; `GET /change-requests/{id}` (CR, targets, snapshot with `criticality_counts`, `highest_criticality`, `model_changed_since`, `required_approvals`, `conditions`, `timeline`); `PATCH /change-requests/{id}` (`If-Match`, draft only).
- `POST /change-requests/{id}/transitions` (`If-Match`) `{to, acknowledged_conditions?, note?}`.
- `POST /change-requests/{id}/decisions` `{as: cab|team, team?, decision, conditions?, reason?}`.
- Errors: `403 /problems/forbidden`, `404`, `409 /problems/invalid-transition`, `409 /problems/decision-closed`, `412 /problems/stale`, `428 /problems/precondition-required`, `422 /problems/validation`, `422 /problems/secret-detected`. Shapes in hub issues #26–#28.
- Web routes: `/changes`, `/changes/new`, `/changes/:id`, `/approvals`.

## Data

- `change_requests` (with `provider`, `external_ref`, `external_url`, `change_type`, `status`, `version`), `cr_targets(cr_id, environment, node_id)`, `cr_impact_snapshots(cr_id, taken_at, payload jsonb)`, `cr_required_approvals(cr_id, approver_kind, team_id)`, `cr_decisions` (current decision per approver; earlier ones live in `change_log`).
- Owned by `arch-api` migrations ([ADR-0004]); kept indefinitely like the change log.

## Non-functional

- [NFR-005]: submitting a CR computes its snapshot within the impact query budget (under 2 s on the 2,000-node / 10,000-edge graph).
- [NFR-006]: the snapshot is a list; forms are labelled and announce errors.
- Deciding and approving roles are enforced in the service layer; adding the `cab` role is under Always escalate.

## Open questions

- Standard and emergency changes, CAB meetings and voting, notifications, and external ITSM providers are later work ([BR-052]). — khajonpot
