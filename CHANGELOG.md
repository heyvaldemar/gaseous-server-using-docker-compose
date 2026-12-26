# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **`gaseousgames/gaseousserver:v1.7.14` moved to `gaseousgames/gaseousserver:v2.0.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.3.24] - 2026-12-18

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:941d9c397e4e…` to `sha256:1701c98c915d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.23] - 2026-12-17

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:dfa0119fead6…` to `sha256:941d9c397e4e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:221c31c85c22…` to `sha256:a106fece95d9…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.22] - 2026-12-11

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:e7db1d52872c…` to `sha256:dfa0119fead6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.21] - 2026-12-09

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:00c9734983e7…` to `sha256:e7db1d52872c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **ShellCheck 0.12.0 no longer fails this template's CI.** The test scripts had `grep -q` at the end of a pipe under `pipefail`. `grep -q` quits at the first match, the producer can then die of SIGPIPE, and the pipeline's exit code becomes a race: a check could fail or pass by timing. They now read the whole stream (`grep PATTERN >/dev/null`), which keeps the same meaning without the race (ShellCheck SC2337). The lint job runs ShellCheck 0.12.0 pinned by digest instead of `:stable`, so a new ShellCheck arrives as a refresh on a branch and not as a red main.

## [1.3.20] - 2026-12-03

### Security

- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:3142de550b6c…` to `sha256:221c31c85c22…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Changed

- **Traefik 3.7 moved to 3.8.** Traefik 3.7 left support on 2026-11-23; 3.8.0 is the supported line. The pin moved from `3.7` to `3.8@sha256:00c9734983e7…` (the multi-arch index digest, checked against Docker Hub). Nothing in this template's Traefik configuration is on the 3.8 migration list: the changes are to the Kubernetes Gateway API and Ingress-NGINX providers, wildcard ACME hosts, BasicAuth passwords over 1024 bytes and path-sanitising edge cases. Deployment Verification runs the stack on it.

## [1.3.19] - 2026-11-29

### Security

- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:a8992b5e5404…` to `sha256:3142de550b6c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.18] - 2026-11-24

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b7b1b31e6440…` to `sha256:649c6476d4c4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.17] - 2026-11-21

### Security

- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:5e73baf8179b…` to `sha256:a8992b5e5404…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.16] - 2026-11-14

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c1ea95f3b3ea…` to `sha256:b7b1b31e6440…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.15] - 2026-11-13

### Security

- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:d1891ede5a55…` to `sha256:5e73baf8179b…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.14] - 2026-11-12

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f4bb143d1135…` to `sha256:c1ea95f3b3ea…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [1.3.13] - 2026-11-08

### Security

- **The database password is no longer on any command line.** The backup loop ran `mariadb-dump -p"…"`, and `gaseous-server-restore-database.sh` handed the password to `docker exec -e MYSQL_PWD=…`. Both put the value in a process's arguments, and every user on the host reads those with `ps`: `/proc/<pid>/cmdline` is world-readable, and the host sees every container's processes. The client overwrites its copy once it has parsed it, but only after it was readable, and the overwrite leaves the password's length on show as a row of `x`. Now the client reads `MYSQL_PWD` from its environment, set inside the container, and the password never leaves the backups container. Verified on the pinned `mariadb:11.4`: it reads the variable (a wrong value is refused with 1045) and prints no warning. CI proves it on every run: one backup is held open by a table lock while every command line on the runner and in the backups container is read, and a sampler reads every command line on the runner for the whole suite. Neither may contain the password, compared through a file so the value is never printed.

## [1.3.12] - 2026-11-06

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:68ae5fe5b64c…` to `sha256:f4bb143d1135…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.11] - 2026-11-04

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:e9338a01a433…` to `sha256:68ae5fe5b64c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.10] - 2026-10-31

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1336e85aaed2…` to `sha256:e9338a01a433…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.9] - 2026-10-27

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c8a121e4bb13…` to `sha256:1336e85aaed2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:250e1609e93c…` to `sha256:d1891ede5a55…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.8] - 2026-10-23

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:22a759fb803a…` to `sha256:c8a121e4bb13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.7] - 2026-10-22

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:6d3e069ee484…` to `sha256:22a759fb803a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.6] - 2026-10-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:0f6150202bc1…` to `sha256:6d3e069ee484…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.5] - 2026-10-17

### Security

- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:1292844148b3…` to `sha256:250e1609e93c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.4] - 2026-10-16

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:575fa15b1350…` to `sha256:0f6150202bc1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Added

- **CI fails on an anonymous volume.** A `VOLUME` an image declares and no mount covers becomes an anonymous volume: never backed up, and replaced by an empty one on `down`/`up`. The deployment verification now inspects every container it starts and fails on one, unless `.github/anonymous-volumes` lists it with the reason. GLPI's data lived in exactly such a volume from 2026-08-31 to 2026-10-11.

## [1.3.3] - 2026-10-09

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b588cb566045…` to `sha256:575fa15b1350…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.2] - 2026-10-07

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:24841fe2de73…` to `sha256:b588cb566045…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [1.3.1] - 2026-10-02

### Security

- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:70cc072b29b4…` to `sha256:1292844148b3…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.3.0] - 2026-09-26

### Added

- **Traefik's timeouts on the HTTPS entry point can be set from `.env`.**
  `TRAEFIK_READ_TIMEOUT`, `TRAEFIK_WRITE_TIMEOUT` and `TRAEFIK_IDLE_TIMEOUT`
  default to Traefik's own values (60s, 0s, 180s), so nothing changes unless
  you set them. Traefik reads its static configuration from one source, here
  the command in the compose file, and an override file can only replace that
  command whole; a variable is the way to tune it and keep taking updates.
  The same change was asked for in the [Keycloak template](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose), and every template in the fleet gets it at once.

## [1.2.1] - 2026-09-23

### Fixed

- **Both restore scripts pointed at directories the stack does not use.** The
  database script listed `/srv/gaseous-server-mariadb/backups` while dumps are
  written to `/srv/gaseous-mariadb/backups`; the data script listed, filtered
  and cleared three paths that do not exist in this stack. Run on the day they
  were needed, both would have offered nothing to restore. They now take every
  path and name from the running backups container, accept the file name as an
  argument, and CI runs them: a marker written after a backup must be gone once
  that backup is restored, for the database and for the application data.
- **The version check called any difference "behind"**, including being ahead.
  It compares by order now, as the rest of the fleet does.

### Added

- **OpenSSF Scorecard**, which every public repository in the fleet carries.

## [1.2.0] - 2026-09-23

### Fixed

- **A data backup was named a backup on tar's exit code alone.** It is read back with `tar -tzf` before it is renamed into place; an exit code has never been a statement about whether the archive opens.
- **A Trivy scan that could not finish read as success.** `continue-on-error` hid exactly that case, and the SARIF upload after it was skipped too.
- **The README carried two Security notes sections**, one of them saying the old passwords could not be taken out of the history. They can, and have been.

### Changed

- **Published.** This repository was private while an earlier `.env` carrying two database passwords sat in its history. That file has been removed from every commit before publication, and a full-history secret scan finds nothing; the earlier tags keep their versions.
- **Checked daily**, as the security policy already said; the schedule was weekly.
- **The freshness check has its own workflow, Pin Freshness**, so the badge says whether the stack boots rather than whether a pin is one version behind.
- **`./update.sh`** moves a deployment between release tags, refuses a major version unattended and names any newly required variable before anything moves.
- **Every CI run upgrades from the previous release** on the same volumes before the smoke tests, so a release is proven on data a deployed host already has.
- **What the repository does not contain** is stated in the README: no ROM, BIOS or firmware, and no pointer to any.

## [1.1.2] - 2026-09-21

### Security

- **`traefik:3.7` and `mariadb:11.4` repushed upstream; the pins follow them.** The same refresh was pushed on 2026-09-21 and reverted by fleet triage, which read the run's overall conclusion as a verdict on the change. Everything that verifies the deployment had passed — compose up, the HTTPS smoke test, all three Trivy scans, the linter — and the only red job was the freshness alarm, which goes red whenever any pin here lags upstream and says nothing about the digest just written. The triage no longer judges that way.

## [1.1.1] - 2026-09-14

### Security

- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:611a2fcc5fa7…` to `sha256:80494b981069…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.0] - 2026-09-04

### Fixed

- **A failed database dump reported success.** The backup ran under `sh` with
  no `pipefail`, so the exit status of `mariadb-dump | gzip` was gzip's, and
  gzip is perfectly happy compressing an error message into a valid archive.
  Nothing was logged either way. The loop now runs under `bash -c` with
  `set -o pipefail`, names every outcome with a timestamp and a byte count,
  and writes each file to `<name>.partial`, renaming it only once the write
  succeeded, so the real name never exists unless the file behind it is whole.

### Added

- **The hardening this repository had missed.** It carried the digest pins and
  the CI, but not the container hardening the rest of the fleet has been
  running for two months: `no-new-privileges` on all four services,
  `cap_drop: ALL` with a minimal `cap_add` on MariaDB, Traefik and the backup
  sidecar, memory and CPU limits as `.env`-overridable defaults, and a sixty
  second shutdown grace period for MariaDB so an InnoDB flush is not cut short
  by SIGKILL.
- **Backup and restore tested end to end in CI.** The same suite the rest of
  the fleet runs, against the live stack: the backup is produced, readable and
  contains real dump content, a failure is detected when the database is down,
  a restore genuinely replaces state, and pruning keeps the recent files.

## [1.0.0] - 2026-09-01

First semver release. Brings this template to the fleet standard established
in [keycloak-traefik-letsencrypt-docker-compose](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose)
v1.2.0.

### Changed

- **Gaseous Server pinned to v1.7.14, MariaDB to 11.4 LTS, Traefik to
  3.7** (3.2's Docker client cannot talk to Docker Engine 29), all by
  `tag@sha256:digest` in the compose `x-images` block. `git pull`
  delivers the tested combination; `.env` carries only secrets and
  deliberate overrides. IGDB credentials are optional now.

### Fixed

- Backup-loop variables are `$$`-escaped so the container shell resolves
  them at runtime; shellcheck findings in both restore scripts.

### Added

- **Deployment Verification workflow**: shellcheck + actionlint; Trivy
  scans of all three pinned images; weekly `check-pin-freshness` (digest
  drift + Gaseous and Traefik release lag); and a deploy-and-test job
  that boots the stack and requires the UI to answer through Traefik.
- `.env.example`; `.env` gitignored.

[Unreleased]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.3.24...HEAD
[1.3.24]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.3.23...v1.3.24
[1.3.23]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.3.22...v1.3.23
[1.3.22]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.3.21...v1.3.22
[1.3.21]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.3.20...v1.3.21
[1.3.20]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.3.19...v1.3.20
[1.3.19]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.3.18...v1.3.19
[1.3.18]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.3.17...v1.3.18
[1.3.17]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.3.16...v1.3.17
[1.3.16]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.3.15...v1.3.16
[1.3.15]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.3.14...v1.3.15
[1.3.14]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.3.13...v1.3.14
[1.3.13]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.3.12...v1.3.13
[1.3.12]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.3.11...v1.3.12
[1.3.11]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.3.10...v1.3.11
[1.3.10]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.3.9...v1.3.10
[1.3.9]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.3.8...v1.3.9
[1.3.8]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.3.7...v1.3.8
[1.3.7]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.3.6...v1.3.7
[1.3.6]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.3.5...v1.3.6
[1.3.5]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.3.4...v1.3.5
[1.3.4]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.3.3...v1.3.4
[1.3.3]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.3.2...v1.3.3
[1.3.2]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.3.1...v1.3.2
[1.3.1]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.2.1...v1.3.0
[1.1.2]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/heyvaldemar/gaseous-server-using-docker-compose/releases/tag/v1.0.0
