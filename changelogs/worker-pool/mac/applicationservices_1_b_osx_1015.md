# worker pool: applicationservices_1_b_osx_1015

Changelog for the `applicationservices_1_b_osx_1015` mac worker pool (role + role Hiera), maintained by RelOps Herald. Newest entries first.

<!-- HERALD:ENTRIES -->
<!-- herald:commit=f586b6700c3a43050654bc7d73e4d246ca1ccc66 -->
## mac builders: generic-worker 118.0.0 on level 1 (wave 1) (#1571)

[`f586b6700c3a`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/f586b6700c3a43050654bc7d73e4d246ca1ccc66) · 2026-12-16T09:06:04-05:00 · @rcurranmoz · [PR #1571](https://github.com/mozilla-platform-ops/ronin_puppet/pull/1571)

Adds a role-owned `taskcluster_version: 118.0.0` override to wave-1 mac builder roles (gecko, applicationservices, nss, enterprise, mozillavpn on various macOS versions), read by profiles::worker ahead of vault's shadowed `worker.taskcluster_version`; requires macOS 12+ with Go 1.27. Also updates worker-runner.sh.erb to handle the plain `multiuser` generic-worker engine by extracting the current task user from next-task-user.json and preparing its task directory, mirroring the existing multiuser-static handling.

Files:
  - `data/roles/applicationservices_1_b_osx_1015.yaml`

Tags: `generic-worker` `hiera` `mac-builders` `version-bump` `worker-runner`
