VERDICT: PASS

## Summary
- arch-api adds `GET /api/v1/impact/{environment}/{id}` (viewer). The `Impact*` schemas in `api/openapi.yaml` match the spec Contract field by field. The change is additive.
- arch-web `src/api/impact.ts` uses the generated types. It sends `max_depth` and `edge_types`, and leaves `edge_types` out when every type is selected. It uses `querySerializer` with `explode:false`, which matches the API's `explode: false` form parameter.
- 404 and 422 handling matches on both sides: the web reads `error.type` into `ApiError`.
- No env vars, migrations or arch-deploy changes are needed. Merge order arch-api then arch-web keeps every intermediate state working.

## Findings
None.

## Notes
- Non-blocking: I did not run the integration tests (they need services). The nil-slice-to-`[]` handling for `upstream`, `downstream` and `edges` is visible in `buildImpact`.
- Non-blocking: I did not check `by_team` empty-object serialization against the web's `by_team[team]?.[side]` use. The web code is null-safe.
