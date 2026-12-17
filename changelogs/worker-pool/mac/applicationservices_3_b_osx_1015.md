# worker pool: applicationservices_3_b_osx_1015

Changelog for the `applicationservices_3_b_osx_1015` mac worker pool (role + role Hiera), maintained by RelOps Herald. Newest entries first.

<!-- HERALD:ENTRIES -->
<!-- herald:commit=c11a2135959bf3d33b0805fc7654590ba791d64f -->
## mac builders: generic-worker 118.0.0 on level 3 (wave 2) (#1577)

[`c11a2135959b`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/c11a2135959bf3d33b0805fc7654590ba791d64f) · 2026-12-17T08:37:40-05:00 · @rcurranmoz · [PR #1577](https://github.com/mozilla-platform-ops/ronin_puppet/pull/1577)

Adds a role-owned `taskcluster_version: '118.0.0'` key to nine level 3 macOS builder role YAMLs, which `profiles::worker` reads ahead of vault's `worker.taskcluster_version` (the stale `60.3.4` under `worker:` is now shadowed and unused). This is wave 2 of the generic-worker 118.0.0 rollout, which requires macOS 12+ (Go 1.27).

Files:
  - `data/roles/applicationservices_3_b_osx_1015.yaml`

Tags: `generic-worker` `taskcluster` `hiera` `macos` `dependency-bump`
