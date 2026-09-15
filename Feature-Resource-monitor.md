**English** · [Tiếng Việt](Feature-Resource-monitor-vi) · [中文](Feature-Resource-monitor-zh)

# Resource monitor

Since **1.3.1**: a small, honest chip in the sidebar showing what SkimMail's
own process — and the machine under it — is actually doing, without needing
to SSH in or stand up separate monitoring for a self-hosted mail reader.

## What this solves

Most self-hosters running SkimMail are on a small box: a cheap VPS, a
Raspberry Pi, a spare machine at home. "Is this thing straining?" is a
reasonable question to be able to answer from inside the app itself, without
opening a terminal or wiring up Prometheus for one process.

## Turning it on

**Settings ▸ Appearance ▸ Show resource monitor**, off by default. This is a
per-device preference stored in the browser (`localStorage`), like the
screen's other display toggles — it does not sync between devices and is not
a server setting.

## Where it shows

A quiet, monospace chip in the sidebar footer — process memory and CPU as two
numbers, updated live. Clicking it opens a popover with three groups and a
60-second sparkline for each:

- **Process** — resident memory (RSS) and CPU as a percentage of one core.
- **Machine** — total and used memory, CPU across all cores, core count, and
  whether the numbers reflect **cgroup v2 limits** rather than the host's
  (shown as a footnote when running in Docker).
- **Disk**, all rooted at `DATA_DIR` — the database file's size, the blob
  cache's size (see [Message body cache](Feature-Message-body-cache)), the
  total under `DATA_DIR`, and the filesystem's total/free space.

## Zero cost when off, honest when a number can't be measured

The toggle gates more than visibility: while it is off, the component does
not mount at all — no timer, no fetch, nothing running. The server side
matches this exactly: every sample is computed **on demand**, per request,
with no background goroutine of its own, so an instance where nobody has ever
opened the popover pays nothing for this feature either.

**A field the current platform genuinely cannot measure reports `-1`, never
a fabricated number.** On macOS, for instance, there is no whole-machine CPU
counter or used-memory figure available from the Go standard library alone,
so those two show as unmeasurable rather than guessed. The disk numbers are
the one potentially expensive sample (walking `DATA_DIR`), so they are cached
for up to 60 seconds rather than recomputed on every 3-second poll.

## Limits

| | |
|---|---|
| Available since | 1.3.1 |
| Role | the toggle is reachable by any signed-in user (Appearance is viewer-level), but the data behind it (`GET /api/system/stats`) requires **operator** — a viewer who turns this on sees the chip stuck at "…" and never sees a number |
| Scope | per device (`localStorage`), default off |
| Sample rate | every 3 s while open and the tab is visible; paused while the tab is hidden |
| Disk sample | cached, refreshed at most once every 60 s |
| Cost when off | zero — no client timer, no server sampling |

## What it does not do

- **It is not a monitoring system.** There is no history beyond the
  60-second, 20-sample window kept in the browser tab; nothing is persisted,
  exported, or graphed anywhere on the server.
- **It never alerts.** There is no threshold and no tie-in to
  [Notifications](Feature-Notifications) — it is a number you check by
  looking, not one that reaches out to you.
- **It cannot answer for a platform gap.** A `-1` on macOS's machine CPU/used
  memory is the honest answer, not a bug to work around.

## See also

- [Message body cache](Feature-Message-body-cache) — what makes up the "blob"
  share of the disk numbers
- [Operations](Operations) — the other places SkimMail shows you a real,
  live number instead of guessing (log file usage, cache usage)

---

SkimMail · skimmail@base101.app · 2026-09-15 · commit `dffbb18`
