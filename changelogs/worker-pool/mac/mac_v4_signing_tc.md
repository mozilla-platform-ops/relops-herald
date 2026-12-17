# worker pool: mac_v4_signing_tc

Changelog for the `mac_v4_signing_tc` mac worker pool (role + role Hiera), maintained by RelOps Herald. Newest entries first.

<!-- HERALD:ENTRIES -->
<!-- herald:commit=b52b9ebb95d8d66a60eb137c7dcecc4ecf40b9b8 -->
## mac_signing: add the tc signer flavor for Taskcluster worker binaries (#1512)

[`b52b9ebb95d8`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/b52b9ebb95d8d66a60eb137c7dcecc4ecf40b9b8) · 2026-12-17T13:40:12-07:00 · @hneiva · [PR #1512](https://github.com/mozilla-platform-ops/ronin_puppet/pull/1512)

Adds a new `tc-prod` scriptworker flavor for signing Taskcluster worker binaries (start-worker, generic-worker-multiuser), including a new `mac_v4_signing_tc` role/hiera data, hostname regex mapping for `tc-mac-v4-signing*` hosts, and `taskcluster` cot_product support in the signing_worker module and script_config template. Also adds a `tcbld` dep-signing user entry under the existing `dep-prod` scriptworker config.

Files:
  - `data/roles/mac_v4_signing_tc.yaml`
  - `modules/roles_profiles/manifests/roles/mac_v4_signing_tc.pp`

Tags: `mac-signing` `scriptworker` `hiera` `new-role` `taskcluster`
