# Changelog

## Unreleased

- `daemonsentry.__version__` said 1.0.0 while the package was 0.1.0. The package now takes its version from the module, and CI compares the two.
- `retire()` / `unretire()` (CLI `retire`, `unretire`): a decommissioned or moved daemon reads `retired` (clean exit), never speaks for
  the fleet while another host's row is active, and a fresh heartbeat ends the retirement. Existing SQLite stores gain the column in place.
- Work-driven daemons: `census(pending_work={name: oldest_pending_age_s | None})` (CLI `--pending NAME=SECONDS|none`) turns a late or
  dead daemon with an empty input queue into `idle`; waiting work it ignores keeps the verdict; `idle` exits clean.
- A daemon that has never beaten is `pending` (not `dead`) until `new_daemon_grace` cadences (default 2) have
  passed since it was registered; after that it is `dead` as before. `pending` exits clean.

## 0.1.0 - 2026-07-31

First public version.

- Full offline self-test (`python -m daemonsentry --self-test`)
- MIT licensed
