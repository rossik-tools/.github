# carriers `/v1` contract (canonical)

The interface between the Route Planner and the carriers module (repo `rossik-tools/carriers`): GPS positions of the
carriers' trucks. Kept here, like the shared Access check, so the Route Planner's CI can test against it without
depending on the carriers repository.

| File | What |
|---|---|
| `v1.schema.json` | JSON Schema (draft 2020-12) of every answer: `$defs` `me`, `vehicles`, `vehicle`, `position`, `source`, `error`, and the request bodies `watchRequest`, `settingsRequest` |
| `v1.example.json` | invented example answers (no real carrier, plate, person or position) |

The full description, routes and status codes: `docs/contract-v1.md` in `rossik-tools/carriers`.

## Rules

- `/v1` only grows: new optional fields may appear, nothing is removed or changed in meaning. A breaking change is
  `/v2`, next to `/v1`.
- The carriers repository holds the same two files under `contract/` and checks its real answers against the schema
  in its end-to-end tests. A change happens there and here in the same round, like the Access check.
- Only invented data in this folder: this repository is public.
- Calls go through the Service Binding to `https://carriers.internal/v1/...` with the person's Access token
  (`Cf-Access-Jwt-Assertion`) and, in production only, the caller secret. Production binds `rossik-carriers`,
  previews and local development bind `rossik-carriers-dev` (invented trucks only).
