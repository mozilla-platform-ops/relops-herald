# worker pool: gecko_1_b_osx_arm64

Changelog for the `gecko_1_b_osx_arm64` mac worker pool (role + role Hiera), maintained by RelOps Herald. Newest entries first.

<!-- HERALD:ENTRIES -->
<!-- herald:commit=fe128af410841d96d3c981314ac7352a224c3173 -->
## gecko-1-b-osx-arm64: raise disk floor to 120 GiB (#1587)

[`fe128af41084`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/fe128af410841d96d3c981314ac7352a224c3173) · 2026-12-17T13:17:46-05:00 · @rcurranmoz · [PR #1587](https://github.com/mozilla-platform-ops/ronin_puppet/pull/1587)

Increased `required_disk_space_mb` from 61440 (60 GiB) to 122880 (120 GiB) for the gecko_1_b_osx_arm64 role, with a comment noting CaR symbol builds peak around 92.5 GiB (bug 2050872) and the change requires generic-worker >= 103.0.1 for directory cache eviction.

Files:
  - `data/roles/gecko_1_b_osx_arm64.yaml`

Tags: `hiera` `role` `gecko` `worker-runner` `disk-space`
<!-- herald:commit=f586b6700c3a43050654bc7d73e4d246ca1ccc66 -->
## mac builders: generic-worker 118.0.0 on level 1 (wave 1) (#1571)

[`f586b6700c3a`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/f586b6700c3a43050654bc7d73e4d246ca1ccc66) · 2026-12-16T09:06:04-05:00 · @rcurranmoz · [PR #1571](https://github.com/mozilla-platform-ops/ronin_puppet/pull/1571)

Adds a role-owned `taskcluster_version: 118.0.0` override to wave-1 mac builder roles (gecko, applicationservices, nss, enterprise, mozillavpn on various macOS versions), read by profiles::worker ahead of vault's shadowed `worker.taskcluster_version`; requires macOS 12+ with Go 1.27. Also updates worker-runner.sh.erb to handle the plain `multiuser` generic-worker engine by extracting the current task user from next-task-user.json and preparing its task directory, mirroring the existing multiuser-static handling.

Files:
  - `data/roles/gecko_1_b_osx_arm64.yaml`

Tags: `generic-worker` `hiera` `mac-builders` `version-bump` `worker-runner`
<!-- herald:commit=bb63fec04a5567001b18f0233e985596e72291aa -->
## [RELOPS-2214] puppet module power mgmt (#1071)

[`bb63fec04a55`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/bb63fec04a5567001b18f0233e985596e72291aa) · 2026-07-16T10:03:50-07:00 · @markcor

Adds a new `macos_power_management` module using `pmset` exec resources to disable sleep, display sleep, and disk sleep while enabling wake-on-LAN and autorestart, replacing the old `macos_mobileconfig_profiles::power_management` class in the `power_management` profile. The `power_management` profile is now also included in several macOS roles (enterprise, gecko, nss) that previously lacked it.

Files:
  - `modules/roles_profiles/manifests/roles/gecko_1_b_osx_arm64.pp`

Tags: `macos` `power-management` `puppet-module` `roles-profiles` `hiera`
<!-- herald:commit=ee98aa6d86f74ab7f54186a2b193d1f0d7ed3d2d -->
## herald test: revert 20 ronin commits (baseline reset for replay)

[`ee98aa6d86f7`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/ee98aa6d86f74ab7f54186a2b193d1f0d7ed3d2d) · 2026-07-16T09:59:49-07:00 · @markcor

Reverts a batch of 20 prior commits as a baseline reset for replay testing, rolling back CI workflow changes (Ruby setup, cache keys), removal of `.ruby-version` pinning, Gemfile/Gemfile.lock updates, README instructions, the `kitchen_docker` script, mac staging test workflow (removing 1015 pool try support), and numerous module/role/profile files across macOS, Linux, and reprovision_runner components.

Files:
  - `modules/roles_profiles/manifests/roles/gecko_1_b_osx_arm64.pp`

Tags: `revert` `ci` `ruby` `gemfile` `baseline-reset`
