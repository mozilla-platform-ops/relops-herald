# worker pool: gecko_t_osx_1015_r8

Changelog for the `gecko_t_osx_1015_r8` mac worker pool (role + role Hiera), maintained by RelOps Herald. Newest entries first.

<!-- HERALD:ENTRIES -->
<!-- herald:commit=869ac16f4ff9c9f444a7cecbddb8d6b0d4c3cd5f -->
## gecko_t_osx_1015_r8: generic-worker 119.0.0 (Catalina build), multiuser-static (#1579)

[`869ac16f4ff9`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/869ac16f4ff9c9f444a7cecbddb8d6b0d4c3cd5f) · 2026-12-17T15:18:50+01:00 · @petemoore · [PR #1579](https://github.com/mozilla-platform-ops/ronin_puppet/pull/1579)

Updates gecko_t_osx_1015_r8 to generic-worker 119.0.0 using the darwin-amd64-catalina build (since Go 1.25+ binaries don't run on macOS 10.15), and switches the worker engine from `simple` to `multiuser-static`. Adds adhoc signing of `start-worker` and `generic-worker-multiuser` so cdhash-anchored TCC grants aren't skipped, and updates the sudoers integration test since worker-runner now runs as a root LaunchDaemon (no longer needing the cltbld `run-puppet.sh` sudo grant).

Files:
  - `data/roles/gecko_t_osx_1015_r8.yaml`

Tags: `puppet` `hiera` `taskcluster` `generic-worker` `macos` `security`
<!-- herald:commit=d815e3ff11b4805f101c43ef77f55d8cc5a822b9 -->
## Reset root's LaunchServices db on 1015 testers when it passes 60 MB (#1576)

[`d815e3ff11b4`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/d815e3ff11b4805f101c43ef77f55d8cc5a822b9) · 2026-12-15T14:47:00-05:00 · @rcurranmoz · [PR #1576](https://github.com/mozilla-platform-ops/ronin_puppet/pull/1576)

Adds a `reset_threshold_mb` option to the `macos_lsdb` module, with a new `lsdb-reset.sh` script that checks root's LaunchServices database size and moves it aside plus reboots once it exceeds the threshold, preventing stale per-task Firefox.app registrations from stalling `runningboardd` and process launches. The `gecko_t_osx_1015_r8` and `gecko_t_osx_1015_r8_staging` roles now include the `macos_lsdb` profile and set `lsdb_reset_threshold_mb: 60` in Hiera.

Files:
  - `data/roles/gecko_t_osx_1015_r8.yaml`
  - `modules/roles_profiles/manifests/roles/gecko_t_osx_1015_r8.pp`

Tags: `macos` `puppet` `hiera` `launchservices` `reliability`
<!-- herald:commit=bb63fec04a5567001b18f0233e985596e72291aa -->
## [RELOPS-2214] puppet module power mgmt (#1071)

[`bb63fec04a55`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/bb63fec04a5567001b18f0233e985596e72291aa) · 2026-07-16T10:03:50-07:00 · @markcor

Adds a new `macos_power_management` module using `pmset` exec resources to disable sleep, display sleep, and disk sleep while enabling wake-on-LAN and autorestart, replacing the old `macos_mobileconfig_profiles::power_management` class in the `power_management` profile. The `power_management` profile is now also included in several macOS roles (enterprise, gecko, nss) that previously lacked it.

Files:
  - `modules/roles_profiles/manifests/roles/gecko_t_osx_1015_r8.pp`

Tags: `macos` `power-management` `puppet-module` `roles-profiles` `hiera`
<!-- herald:commit=ee98aa6d86f74ab7f54186a2b193d1f0d7ed3d2d -->
## herald test: revert 20 ronin commits (baseline reset for replay)

[`ee98aa6d86f7`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/ee98aa6d86f74ab7f54186a2b193d1f0d7ed3d2d) · 2026-07-16T09:59:49-07:00 · @markcor

Reverts a batch of 20 prior commits as a baseline reset for replay testing, rolling back CI workflow changes (Ruby setup, cache keys), removal of `.ruby-version` pinning, Gemfile/Gemfile.lock updates, README instructions, the `kitchen_docker` script, mac staging test workflow (removing 1015 pool try support), and numerous module/role/profile files across macOS, Linux, and reprovision_runner components.

Files:
  - `modules/roles_profiles/manifests/roles/gecko_t_osx_1015_r8.pp`

Tags: `revert` `ci` `ruby` `gemfile` `baseline-reset`
