# worker pool: mac_v4_signing_ff_ent_prod

Changelog for the `mac_v4_signing_ff_ent_prod` mac worker pool (role + role Hiera), maintained by RelOps Herald. Newest entries first.

<!-- HERALD:ENTRIES -->
<!-- herald:commit=984d241461ce7b8b3c7b4408e7cfd4ce915f01ce -->
## feat(mac signers): Bug 2104583 report failed periodic Puppet runs to Sentry (#1572)

[`984d241461ce`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/984d241461ce7b8b3c7b4408e7cfd4ce915f01ce) · 2026-12-14T08:24:21-07:00 · @hneiva · [PR #1572](https://github.com/mozilla-platform-ops/ronin_puppet/pull/1572)

Adds a new `macos_sentry_cli` module and `sentry_cli` profile that installs sentry-cli and writes a DSN file (`/etc/sentry_dsn`), and includes the profile on all mac_v4_signing roles (adhoc, dep, dep_vms, ff_ent_prod, ff_prod, tb_prod, vpn_prod). The periodic Puppet run script (`puppet-darwin-run-puppet.sh.erb`) now tracks failure stage/exit code/sha and reports failed updates or applies to Sentry via sentry-cli with a timeout and best-effort delivery, and also fixes exit-code handling for `--detailed-exitcodes` (0/2 success) when checking for logged errors. CircleCI kitchen config adds a test Sentry DSN secret.

Files:
  - `modules/roles_profiles/manifests/roles/mac_v4_signing_ff_ent_prod.pp`

Tags: `sentry` `monitoring` `macos` `puppet` `new-module`
