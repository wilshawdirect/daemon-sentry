# daemon-sentry

[![CI](https://github.com/wilshawdirect/daemon-sentry/actions/workflows/ci.yml/badge.svg)](https://github.com/wilshawdirect/daemon-sentry/actions/workflows/ci.yml)

Checks whether your background jobs are alive by looking at when they last sent a heartbeat, compared with how often each one is supposed to run.
It does not trust a job's own "I'm fine" status: `Sentry.census()` recomputes the verdict from timestamps. Python standard library only.

## Example

```python
from daemonsentry import Sentry, SQLiteBackend, format_table

DAY = 86400
now = 1_780_000_000.0  # a fixed time, so the output below is repeatable
sentry = Sentry(SQLiteBackend(":memory:"))

# a weekly job whose last beat was 5 days ago
sentry.register("weekly-digest", cadence_s=7 * DAY, at=now - 30 * DAY)
sentry.beat("weekly-digest", at=now - 5 * DAY)

# a 2 minute job whose last beat was 20 minutes ago, but which says it is fine
sentry.register("queue-poller", cadence_s=120, at=now - 30 * DAY)
sentry.beat("queue-poller", at=now - 1200)
sentry.claim("queue-poller", "healthy", at=now - 1200)

# a 10 minute job whose last beat was 20 minutes ago
sentry.register("metrics-rollup", cadence_s=600, at=now - 30 * DAY)
sentry.beat("metrics-rollup", at=now - 1200)

print(format_table(sentry.census(now=now)))
```

Output:

```text
NAME               VERDICT          AGE  CADENCE HOSTS  NOTES
-------------------------------------------------------------
metrics-rollup     LATE           20.0m    10.0m     1  last heartbeat 20.0m ago = 2.0x its 10.0m cadence
queue-poller       CONFLICTED     20.0m     2.0m     1  stored status says 'healthy' but heartbeats say dead (green-but-dead)
weekly-digest      HEALTHY         5.0d     7.0d     1  last heartbeat 5.0d ago = 0.7x its 7.0d cadence
```

The weekly job is fine at 5 days old, the 10 minute job is `late` at 2x its cadence, and the 2 minute job is flagged `CONFLICTED` because it says "healthy" while its heartbeats say it is dead (`late` is up to 3x cadence, `dead` is beyond that; both factors are arguments to `Sentry`). The same thing works from the command line:

```bash
python -m daemonsentry --db fleet.db register queue-poller --cadence 120 --host worker-1
python -m daemonsentry --db fleet.db beat queue-poller --host worker-1
python -m daemonsentry --db fleet.db census
```

`census` exits 0 when all is well, 1 if something is late and 2 if something is dead or conflicted (`_census_exit_code` in `daemonsentry/__main__.py`), so you can put it in cron and act on the exit code.

Other things the census knows about, all in `daemonsentry/core.py`: errors that a later successful beat has superseded are ignored, the same name on several hosts is judged by its newest beat with per-host detail kept, a daemon that was never started goes from `pending` to `dead` after two cadences, a work-driven daemon with nothing to do can be marked `idle` (`pending_work=`), and `retire()` keeps a switched-off daemon as `retired` history.

## Install

Needs Python 3.11 or newer. No dependencies. Not on PyPI.

```bash
pip install git+https://github.com/wilshawdirect/daemon-sentry
# or from a clone
pip install -e .
python -m daemonsentry --self-test
```

Heartbeats are stored in SQLite (`SQLiteBackend`, the default) or a JSON file (`JSONFileBackend`, pass `--backend json`).

## What's missing

- No PyPI release, and no pytest suite. The only tests are the 23 offline checks in `daemonsentry/selftest.py`.
- It does not alert anyone. It prints a table or JSON and sets an exit code; paging is up to you.
- It keeps only the latest heartbeat, error and claim per (name, host), so there is no history and no way to spot a daemon that keeps flapping.
- `JSONFileBackend` rewrites the whole file on every update and has no locking. Use SQLite if more than one process writes heartbeats.
- Timestamps come from `time.time()` on whichever machine records them. Clock differences between hosts are not corrected.

## License

MIT. Copyright 2026 Wilshaw.
