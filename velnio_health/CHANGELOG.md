# Changelog

## 0.3.8 — Supervisor 2026.12 collection

- Restore Supervisor health and support metrics on stable Supervisor 2026.12.x
  patches. Keep strict validation of the version and response fields.

## 0.3.7 — startup diagnostics (unpublished candidate)

- Report fixed startup/service phase and reason codes without exception payloads,
  credentials, paths or configuration in the caught failure message.
- Preserve exit behavior, transport cleanup, both metrics credentials and
  privilege checks; add no retry or startup dependency.
- A diagnostic code does not prove the cause of a previous exit or current
  service health. Publication and live qualification remain separate steps.

## 0.3.6 — independent monitoring credential (candidate)

- Accept a separately provisioned optional metrics credential while preserving
  the existing credential. Unsafe secondary custody fails closed.
- Preserve the existing listener and heartbeat defaults; no live qualification
  or published image is implied by this source change.

## 0.3.3 — Supervisor 2026.10.5 collector

- Admit the verified Supervisor 2026.10.5 health contract; unknown versions
  remain unsupported and unhealthy or unsupported instances remain fail-closed.
- Preserve existing host profiles, authentication, and listener behavior.

## 0.3.2 — producer report freshness

- Read live System Monitor producer timestamps through a fixed read-only template,
  including unchanged values; keep the existing 90-second source freshness limit.
- Expire individual host samples independently, so a stale optional CPU source
  cannot hide current RAM, temperature, uptime or data-volume measurements.
- Preserve existing authentication, heartbeat inputs, listener and permissions.

## 0.3.0 — optional host metrics source (unpublished)

- Add finite optional System Monitor bindings to the HA app options schema;
  new installs remain disk-only with an empty binding map.
- Accept the additional exact Core 2026.9.3 HAOS source profile after matching
  official System Monitor/state source semantics; live freshness remains unqualified.
- Reuse the enabled heartbeat profile's approved StateAPI without new credentials
  or permissions. Host bindings without that bootstrap path fail closed.
- Preserve heartbeat checks, metrics bearer/token continuity and loopback/NetBird
  listener policy. Offline source/package checks do not qualify an image or host.

## 0.2.0 — enabled release source (unpublished)

- Wire requested image smoke profiles through both platform builds, original build
  evidence and private metadata qualification. Runtime heartbeat remains disabled
  by default; original metrics-only artifacts retain their legacy qualification.
- Require two completed source/version/config-bound platform reports before
  retaining original profile coverage. No image, native or live run is claimed.

- Gate requested heartbeat profile coverage in the existing release and qualification
  APIs and CLIs, preserving legacy metrics-only original artifacts and provenance.
- Document the existing opt-in runtime, private profile/handoff custody and the
  remaining enabled image, native HA and live acceptance gates.
- Add offline profile parity and deterministic shared shutdown-budget/no-replay
  regression coverage. No image, native or live qualification is claimed.

## 0.1.2 — pilot release qualification

- Wait for service readiness before asserting process identity after restart.
  A stable token can already exist while one-time root bootstrap is in progress.

## 0.1.1 — unpublished CI qualification

- Correct the isolated CI container capability set for one-time private state
  initialization. The service still drops all effective capabilities before
  serving; application permissions and runtime behavior are unchanged.
- Keep the unsuccessful, unpublished 0.1.0 source tag immutable.

## 0.1.0 — pilot

- Compose the existing Core/Supervisor/data-volume collectors and scheduler.
- Fixed GET-only Supervisor origin; authenticated metrics on a selected loopback
  or CGNAT overlay address. Manual startup, bounded HTTP workers, no Docker API.
- Stable private metrics token and hard privilege drop before serving requests.
