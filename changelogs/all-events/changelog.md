# All events

Every change we collect across all reporter repos, maintained by RelOps Herald. Grouped by day (newest first) and by platform; times in UTC.

<!-- HERALD:ROWS -->
## Dec 17, 2026

### 🍎 Mac workers

| Time (UTC) | Change&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Worker pools&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Commit&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|---|---|---|---|
| 20:40 | Add tc-prod signer flavor for Taskcluster worker binary mac signing | `mac_v4_signing_tc` | [`b52b9eb`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/b52b9ebb95d8d66a60eb137c7dcecc4ecf40b9b8) · @hneiva<!-- herald:commit=b52b9ebb95d8d66a60eb137c7dcecc4ecf40b9b8 --> |
| 18:17 | gecko-1-b-osx-arm64: raise disk floor to 120 GiB | `gecko_1_b_osx_arm64` | [`fe128af`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/fe128af410841d96d3c981314ac7352a224c3173) · @rcurranmoz<!-- herald:commit=fe128af410841d96d3c981314ac7352a224c3173 --> |
| 14:18 | gecko_t_osx_1015_r8: upgrade to generic-worker 119.0.0 Catalina build, multiuse… | `gecko_t_osx_1015_r8` | [`869ac16`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/869ac16f4ff9c9f444a7cecbddb8d6b0d4c3cd5f) · @petemoore<!-- herald:commit=869ac16f4ff9c9f444a7cecbddb8d6b0d4c3cd5f --> |
| 13:37 | Mac builders: generic-worker 118.0.0 on level 3 (wave 2) | `applicationservices_3_b_osx_1015`, +8 more | [`c11a213`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/c11a2135959bf3d33b0805fc7654590ba791d64f) · @rcurranmoz<!-- herald:commit=c11a2135959bf3d33b0805fc7654590ba791d64f --> |

## Dec 16, 2026

### 🍎 Mac workers

| Time (UTC) | Change&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Worker pools&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Commit&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|---|---|---|---|
| 17:00 | macos_xcode_tools: auto-accept license of selected Xcode.app | — | [`c74aefc`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/c74aefc38ad32a5729d17f57e710de5ee3513577) · @rcurranmoz<!-- herald:commit=c74aefc38ad32a5729d17f57e710de5ee3513577 --> |
| 15:04 | Test generic-worker 119.0.0 catalina build with ad-hoc signing on macOS 10.15 s… | — | [`0f28377`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/0f283773c6af55c789ff6f716ad47a00b47703d9) · @petemoore<!-- herald:commit=0f283773c6af55c789ff6f716ad47a00b47703d9 --> |
| 14:06 | Bump generic-worker to 118.0.0 on level-1 mac builders (wave 1) | `applicationservices_1_b_osx_1015`, +8 more | [`f586b67`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/f586b6700c3a43050654bc7d73e4d246ca1ccc66) · @rcurranmoz<!-- herald:commit=f586b6700c3a43050654bc7d73e4d246ca1ccc66 --> |

### 🐧 Linux workers

| Time (UTC) | Change&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Worker pools&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Commit&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|---|---|---|---|
| 16:44 | Linux generic worker renders WORKER_TYPE_OVERRIDE via Puppet fact, not just pos… | — | [`0d5a3ea`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/0d5a3eac2e07967bfdc0db27dab738e3321162bd) · @aerickson<!-- herald:commit=0d5a3eac2e07967bfdc0db27dab738e3321162bd --> |

### Other

| Time (UTC) | Change&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Worker pools&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Commit&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|---|---|---|---|
| 17:04 | Mac builders retry quitting Setup Assistant for new task users in background | — | [`54f52cb`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/54f52cb07542ede4afe8dcb58637f6ad82d10c3b) · @rcurranmoz<!-- herald:commit=54f52cb07542ede4afe8dcb58637f6ad82d10c3b --> |
| 15:33 | Bump iscript scriptworker-scripts revision in common.yaml | — | [`ea4b764`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/ea4b76479d76a8239e20802312d787f6d574f0a2) · @ahal<!-- herald:commit=ea4b76479d76a8239e20802312d787f6d574f0a2 --> |
| 13:43 | Prevent screen lock after autologin on multiuser Mac builders | — | [`5c8d374`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/5c8d374b0b4a0ba7e97a3d88c8e1d355fb6931ff) · @rcurranmoz<!-- herald:commit=5c8d374b0b4a0ba7e97a3d88c8e1d355fb6931ff --> |

## Dec 15, 2026

### 🍎 Mac workers

| Time (UTC) | Change&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Worker pools&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Commit&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|---|---|---|---|
| 19:47 | Auto-reset LaunchServices db on 1015 testers past 60 MB to fix launch stalls | `gecko_t_osx_1015_r8` | [`d815e3f`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/d815e3ff11b4805f101c43ef77f55d8cc5a822b9) · @rcurranmoz<!-- herald:commit=d815e3ff11b4805f101c43ef77f55d8cc5a822b9 --> |

### Other

| Time (UTC) | Change&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Worker pools&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Commit&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|---|---|---|---|
| 16:57 | Fix macOS git source download to use cdn.kernel.org | — | [`721e4a8`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/721e4a84e9376019da5d956b8cd976010bd55826) · @petemoore<!-- herald:commit=721e4a84e9376019da5d956b8cd976010bd55826 --> |

## Dec 14, 2026

### 🍎 Mac workers

| Time (UTC) | Change&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Worker pools&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Commit&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|---|---|---|---|
| 15:24 | Report failed periodic Puppet runs on mac signers to Sentry (Bug 2104583) | `mac_v4_signing_adhoc`, `mac_v4_signing_dep`, +5 more | [`984d241`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/984d241461ce7b8b3c7b4408e7cfd4ce915f01ce) · @hneiva<!-- herald:commit=984d241461ce7b8b3c7b4408e7cfd4ce915f01ce --> |

### 🐧 Linux workers

| Time (UTC) | Change&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Worker pools&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Commit&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|---|---|---|---|
| 23:10 | Limit xvfb APT update to once a day using a stamp file | — | [`8d8de23`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/8d8de23de52b3d518969ce75fdd1d82a39c4f562) · @aerickson<!-- herald:commit=8d8de23de52b3d518969ce75fdd1d82a39c4f562 --> |

## Dec 11, 2026

### Other

| Time (UTC) | Change&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Worker pools&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Commit&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|---|---|---|---|
| 19:05 | mac builders: prevent Setup Assistant from blocking new task user sessions | — | [`e93fb53`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/e93fb535427846d51dac0ede877222eb0af77f83) · @rcurranmoz<!-- herald:commit=e93fb535427846d51dac0ede877222eb0af77f83 --> |

## Dec 07, 2026

### 🍎 Mac workers

| Time (UTC) | Change&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Worker pools&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Commit&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|---|---|---|---|
| 19:25 | ⚠️ feat(iscript): Bug 2102476 Make adhoc signer follow master branch (#1551) (A… | — | [`9f3ef76`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/9f3ef76df5ff1294b949508ec23348d34c9ba7a6) · @hneiva<!-- herald:commit=9f3ef76df5ff1294b949508ec23348d34c9ba7a6 --> |

### 🐧 Linux workers

| Time (UTC) | Change&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Worker pools&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Commit&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|---|---|---|---|
| 18:45 | ⚠️ linux: upgrade taskcluster components to v115.0.1 (#1499) (AI summary unavai… | — | [`5d5af30`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/5d5af3013bfdadcdd651d9a2fbc6cc7f07c8dc30) · @aerickson<!-- herald:commit=5d5af3013bfdadcdd651d9a2fbc6cc7f07c8dc30 --> |

## Jul 16, 2026

### 🍎 Mac workers

| Time (UTC) | Change&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Worker pools&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Commit&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|---|---|---|---|
| 17:18 | macOS provisioner: retry-hardened Safari automation scripts, auto-BST + mTLS Va… | — | [`23c8566`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/23c856635abba915a8f962cc7f4806115c1686fd) · @markcor<!-- herald:commit=23c856635abba915a8f962cc7f4806115c1686fd --> |
| 17:17 | reprovision_runner: point m4-81 at Hangar's dedicated runner frontend | `gecko_t_osx_1500_m4_reprovision_runner` | [`e21cbf3`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/e21cbf33533305851b0c93ac9249650b5c24b1a4) · @markcor<!-- herald:commit=e21cbf33533305851b0c93ac9249650b5c24b1a4 --> |
| 17:16 | Activate step_renew auto-renewing certs on m4-81 reprovision runner | `gecko_t_osx_1500_m4_reprovision_runner` | [`8198634`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/8198634cda099676d0737758ffbe179b3e4ad543) · @markcor<!-- herald:commit=8198634cda099676d0737758ffbe179b3e4ad543 --> |
| 17:15 | Document ready-to-activate step_renew flip for reprovision_runner role | `gecko_t_osx_1500_m4_reprovision_runner` | [`2b44b10`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/2b44b100865cebad292df032e5c3896a549a6ec7) · @markcor<!-- herald:commit=2b44b100865cebad292df032e5c3896a549a6ec7 --> |
| 17:13 | reprovision_runner role switches to cert_mode: vault with deep-merged hiera sec… | `gecko_t_osx_1500_m4_reprovision_runner` | [`f1b1347`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/f1b1347adff24aa4e212d234f596819c430c6305) · @markcor<!-- herald:commit=f1b1347adff24aa4e212d234f596819c430c6305 --> |
| 17:12 | Add reprovision_runner module/profile/role for on-network runner host | `gecko_t_osx_1500_m4_reprovision_runner` | [`fe873a0`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/fe873a0dad294210a462a06775abec93d0f5be57) · @markcor<!-- herald:commit=fe873a0dad294210a462a06775abec93d0f5be57 --> |
| 17:10 | Add openssl_legacy_cellar package class to fix Catalina toolchain builds | `gecko_3_b_osx_1015` | [`d53fecb`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/d53fecbb16eac8cd6787f8ef164ee210eb9c7bd7) · @markcor<!-- herald:commit=d53fecbb16eac8cd6787f8ef164ee210eb9c7bd7 --> |
| 17:07 | Enable Safari Remote Automation on SIP-enabled macOS 14/15 workers via MDM TCC… | `gecko_t_osx_1500_m4` | [`28dab26`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/28dab26ff79406ae625f91611528183ec06d7d29) · @markcor<!-- herald:commit=28dab26ff79406ae625f91611528183ec06d7d29 --> |
| 17:04 | macos_screenshot_helper: fix empty/blank screenshots via WatchPaths | — | [`c04a80c`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/c04a80c1672956ce47d2a06562662c00843bf68e) · @markcor<!-- herald:commit=c04a80c1672956ce47d2a06562662c00843bf68e --> |
| 17:03 | Add macos_power_management module using pmset, wired into more macOS roles | `enterprise_1_b_osx_arm64`, +12 more | [`bb63fec`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/bb63fec04a5567001b18f0233e985596e72291aa) · @markcor<!-- herald:commit=bb63fec04a5567001b18f0233e985596e72291aa --> |
| 16:59 | Revert 20 ronin commits to reset baseline for replay testing | `enterprise_1_b_osx_arm64`, +13 more | [`ee98aa6`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/ee98aa6d86f74ab7f54186a2b193d1f0d7ed3d2d) · @markcor<!-- herald:commit=ee98aa6d86f74ab7f54186a2b193d1f0d7ed3d2d --> |

### 🐧 Linux workers

| Time (UTC) | Change&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Worker pools&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Commit&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|---|---|---|---|
| 17:33 | Touch gecko_t_linux_2404_talos.pp to test Herald linux-hardware routing | `gecko_t_linux_2404_talos` | [`fb3463b`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/fb3463bb38aa8342b9fbb06a458eaf63a2df0039) · @markcor<!-- herald:commit=fb3463bb38aa8342b9fbb06a458eaf63a2df0039 --> |
| 17:09 | Recover interrupted dpkg, fetch TC binaries from GitHub, and pin Ruby to 3.4.8 | — | [`21a72bb`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/21a72bb1ffad544ef1608cf742b79a9ab6da9b2a) · @markcor<!-- herald:commit=21a72bb1ffad544ef1608cf742b79a9ab6da9b2a --> |
| 17:08 | linux: run apt autoremove when boot partition is full | — | [`5605612`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/56056122229e34ba335796149615396fce01a5bf) · @markcor<!-- herald:commit=56056122229e34ba335796149615396fce01a5bf --> |
| 16:59 | Revert 20 ronin commits to reset baseline for replay testing | — | [`ee98aa6`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/ee98aa6d86f74ab7f54186a2b193d1f0d7ed3d2d) · @markcor<!-- herald:commit=ee98aa6d86f74ab7f54186a2b193d1f0d7ed3d2d --> |

### 🪟 Windows workers

| Time (UTC) | Change&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Worker pools&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Commit&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|---|---|---|---|
| 17:19 | Touch win116424h2azure.pp to test Herald windows-azure routing | `win116424h2azure` | [`2c5b21c`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/2c5b21c4232547efc71b0a3384470f36095255a5) · @markcor<!-- herald:commit=2c5b21c4232547efc71b0a3384470f36095255a5 --> |
| 17:19 | Touch win116424h2hw.pp to test Herald windows-hardware routing | `win116424h2hw` | [`1e54089`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/1e540890ac91a70bd1749c9dad9a5d6a9ef4cdfb) · @markcor<!-- herald:commit=1e540890ac91a70bd1749c9dad9a5d6a9ef4cdfb --> |

### Other

| Time (UTC) | Change&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Worker pools&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Commit&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|---|---|---|---|
| 17:15 | reprovision_runner now also deploys and manages the hangar-screen-agent LaunchD… | — | [`75c660f`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/75c660fdd7877fb4103a1c2fe50f83a0c9e71711) · @markcor<!-- herald:commit=75c660fdd7877fb4103a1c2fe50f83a0c9e71711 --> |
| 17:14 | reprovision_runner: fix git safe.directory config path and pip index for MDC1 h… | — | [`ddc923c`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/ddc923c7d4de357bfd850fa619bb0867689883ec) · @markcor<!-- herald:commit=ddc923c7d4de357bfd850fa619bb0867689883ec --> |
| 17:12 | Bump scriptworker-scripts revision in common.yaml | — | [`20fe730`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/20fe7300a0a8d135bfddc5aa645114e7fb4f50bd) · @markcor<!-- herald:commit=20fe7300a0a8d135bfddc5aa645114e7fb4f50bd --> |
| 17:11 | worker_runner: purge stale generic-worker cache-state on binary version change | — | [`145d164`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/145d164f4eebda0dcd4620ff43d0e8628d087c20) · @markcor<!-- herald:commit=145d164f4eebda0dcd4620ff43d0e8628d087c20 --> |
| 17:06 | Add systemd unit for v3 bitbar devicepool service | — | [`dc77a5b`](https://github.com/mozilla-platform-ops/ronin_puppet/commit/dc77a5bc8aa5d8ab2d2e5de8773042fbcb171ae6) · @markcor<!-- herald:commit=dc77a5bc8aa5d8ab2d2e5de8773042fbcb171ae6 --> |

