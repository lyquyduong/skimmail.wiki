**English** · [Tiếng Việt](Feature-Sync-health-vi) · [中文](Feature-Sync-health-zh)

# Sync and Sync Health

SkimMail syncs on the **server**, in a daemon that runs whether or not anyone
has the app open. Since **1.3.0** there is a board that shows only the accounts
that need attention, and a circuit breaker that stops an account which has been
failing rather than hammering a broken mailbox for ever.

## What this solves

Sync that depends on an open browser tab is not sync — it is a refresh button
with extra steps. SkimMail's daemon holds IMAP IDLE per account so new mail is
already cached when you open the app.

That creates the second problem this page is about: something running
unattended can fail unattended. An account whose password changed keeps
failing, every cycle, for ever, and you find out weeks later. The Sync Health
board and the auto-stop breaker are the two halves of the answer — *show me
only what is wrong*, and *stop retrying what is not going to work*.

## Where it is

**Settings ▸ Sync**, at **operator** level. Per-account status also appears in
**Settings ▸ Accounts**, and the sync switch for a single account lives on its
card.

## How a sync happens

Three triggers, all of them server-side:

- **IMAP IDLE** for the INBOX and watched folders — the real-time path;
- a **background poll** as a fallback, so a dropped IDLE cannot silently stop
  an account (default every 5 minutes);
- **Sync now** for one account, from Settings ▸ Accounts or the Sync Health
  board.

Every run goes through a central scheduler that bounds how many syncs run at
once and how many may *start* per minute, so twenty accounts do not all dial
their providers in the same second.

Inside a run: headers are listed for the account's window, new ones are
inserted, and for each newly inserted message SkimMail derives its bundle,
detects a one-time passcode, records the `List-Unsubscribe` header, and
evaluates your rules. A successful run clears the account's last error and
resets its consecutive-failure counter. Since **1.16.1** it also reconciles
the cache against what the server's INBOX still holds — see
[Removing mail the server no longer has](#removing-mail-the-server-no-longer-has)
below.

## Removing mail the server no longer has

**Since 1.16.1.** Before this release a sync only ever added rows: it listed
what the server had and inserted anything new, and never noticed when
something left. Clear a message from your phone or from webmail and its
cached row stayed here for good — still listed in the inbox, still counted as
unread, still folded into every bundle total.

Each sync now also asks the server which UIDs its INBOX still holds, and
removes the cached rows for messages that are gone — condemning their cached
bodies for the eviction sweeper and dropping their search-index entries
outright.

- **INBOX only.** That is the only mailbox a sync fetches headers for or
  reconciles against; other mailboxes are listed, never synced or checked for
  deletions.
- **A failed lookup removes nothing.** If the mailbox cannot be listed, the
  pass is skipped and logged — only a real answer from the server can trigger
  a removal, never a search that failed.
- **The whole mailbox is checked, not just the sync window.** Reconciling
  against the same windowed search a sync just ran would lose mail, and the
  reason is a mismatch between two dates a message carries. The windowed
  search is resolved by the server on `INTERNALDATE` — when the message
  arrived there — while the date SkimMail stores and shows you is the `Date:`
  header the sender wrote. A message still sitting in your mailbox whose
  `INTERNALDATE` falls outside the window is simply absent from that result,
  and deleting everything absent from it would throw that message away.
  Asking for the complete mailbox removes the ambiguity, at the cost of one
  extra listing per sync.
- **A row with no usable UID is left alone.** It cannot be matched against the
  server's answer, and "cannot prove it is there" is not "proved it is gone".
- **This is local only.** SkimMail never deletes anything on your mail server
  here — it is catching up with a deletion you already made somewhere else.
- **Nothing to run or click.** Mail deleted before you upgrade is cleared on
  the first sync afterwards.

## Sync depth

Sync depth is the header window: how far back SkimMail asks for. The default is
**30 days**; the presets are 30, 90 and **full history** (`0`).

**It is a per-account setting, and only a per-account setting.** Set it on the
account — in the Add Account form, or afterwards in that account's edit screen
in Settings ▸ Accounts. There *is* a "Default sync depth" field on
Settings ▸ Sync, and it currently changes nothing; so does `SYNC_DEPTH_DAYS`.
Both are explained under [Tuning the scheduler](#tuning-the-scheduler) below —
read that before relying on either.

It is worth choosing deliberately, because several other features inherit their
horizon from it. Mail outside the window is never fetched, so it cannot be
searched locally, cannot be starred into the Starred view, and never acquires
the `List-Unsubscribe` signal the unsubscribe shortlist is built from.

## The Sync Health board

**Settings ▸ Sync ▸ Sync health** lists **only** accounts that need attention.
With nothing wrong it says so in one line — there is no table of green rows to
scan.

An account appears in one of three states:

| State | Means | What the board offers |
|---|---|---|
| **Stopped** | sync is off **and** the account is failing — almost always the breaker tripped | Resume sync · Retry now |
| **Degraded** | sync is on and the account is currently failing | Retry now · Stop sync |
| **Paused** | sync is off and nothing is failing — somebody turned it off | Resume sync |

Each row shows the provider's own error text, when the account last synced
successfully, and — while the breaker is armed — a counter like `2/3 fails`, so
you can see an account walking toward being stopped. Filter pills across the top
narrow the list to one state.

## The auto-stop circuit breaker

After **N consecutive failures** an account's background sync is switched off
and its syncer goroutine stops. The default N is **3**;
**Settings ▸ Sync ▸ Stop syncing after failed attempts** changes it, and **0
disables the breaker entirely** (retry for ever).

Only back-to-back failures count: a single success resets the counter to zero.
The threshold is read live on each failure, so changing it does not need a
restart.

When it trips, three things happen at once: the account stops, an
`account_down` alert fires, and — if the egress that account uses has derived
to *down* — a `proxy_down` alert fires too, deduplicated per egress. If the
account is Gmail or Outlook and the failure text looks like an authentication
problem, an `oauth_expiring` alert is raised as well. See
[Notifications](Feature-Notifications).

**Nothing resumes automatically.** That is the point: the breaker exists
because something needs a human — a changed password, an expired OAuth grant, a
dead proxy. Fix the cause, then press **Resume sync**.

## Tuning the scheduler

| Setting | Default | Applies |
|---|---|---|
| Max concurrent syncs | 4 (1–64) | immediately |
| Sync starts per minute | 10 | immediately |
| Max IDLE connections | 0 = no cap | next restart |
| Background poll interval | 300 s (minimum 30) | next restart |
| Client idle grace | 1800 s | next restart |
| Idle downscale when no client | off | next restart |
| Default sync depth | 30 days | **nothing — see below** |
| Stop after failed attempts | 3 (0–50) | immediately |

The corresponding environment variables are `MAX_CONCURRENT_SYNCS`,
`SYNC_RATE_PER_MIN`, `MAX_IDLE_CONNECTIONS`, `BACKGROUND_POLL_INTERVAL`,
`CLIENT_IDLE_GRACE`, `IDLE_DOWNSCALE_WHEN_NO_CLIENT`, `SYNC_DEPTH_DAYS` and
`SYNC_MAX_RETRIES`. For every row above except "Default sync depth", they
supply the **default**, and a value saved in Settings ▸ Sync is stored in the
database and is what the daemon uses from then on. Which plane wins, and why,
is [Configuration](Configuration).

**"Default sync depth" is saved, and nothing reads it.** This one is not the
"per sync" figure it looks like: nothing in the sync path ever consults the
`sync_depth_days` this screen persists, or `SYNC_DEPTH_DAYS` either, once an
account exists. Every account gets its **own** `sync_depth_days` column, fixed
at exactly 30 the moment the account is created (both the Add Account form and
the server's own fallback hardcode 30, regardless of this setting or the
environment) — see [Accounts](Feature-Accounts) for where that actually
happens. If you want a different sync window, set it per account after
creation, in that account's own edit screen. Changing the number here changes
only the number this screen remembers.

**Idle downscale** is worth knowing about if you run on a small box: after the
grace period with no client connected, live IDLE connections are dropped back
to polling to save memory. It never stops syncing — it only changes how the
server waits.

## Limits

| | |
|---|---|
| Available since | 1.3.0 |
| Role | operator |
| Auto-stop threshold | 0–50 consecutive failures, default 3 |
| Concurrency | 1–64 |
| Poll interval floor | 30 s |
| Board scope | accounts you own |

- **Sync is server-side and always on.** Closing the app does not pause it; the
  only switch is per account.
- **Four of the eight knobs need a restart**, and the page says which — they
  shape connections that are already open.
- **The board shows accounts, not folders.** An account whose INBOX syncs fine
  while one other folder fails is not flagged separately.
- **Values are clamped, not rejected.** Ask for 200 concurrent syncs and you
  get 64; ask for a 5-second poll and you get 30.

## What it does not do

- **It does not retry on a backoff curve after an auto-stop.** Stopped is
  stopped until a human resumes it.
- **It does not re-evaluate rules or re-classify mail already stored.** Only
  newly inserted messages go through that path — see
  [Rules and signals](Feature-Rules).
- **It does not sync outward.** SkimMail reads; it does not send. Flag changes
  it makes on your server (read, starred, moved) are the only writes.
- **It does not widen the window retroactively by itself.** Increasing sync
  depth affects the next sync, and mail already outside the old window is only
  fetched when that sync reaches it.
- **It does not alert on a single failure.** One failed cycle is a Degraded row
  on this board, not a notification.

## See also

- [Notifications](Feature-Notifications) — the alerts auto-stop produces
- [Connections and per-account egress](Feature-Connections) — when the cause of
  a Degraded account is the route, not the mailbox
- [Rules and signals](Feature-Rules) — what else runs inside a sync
- [Configuration](Configuration) — the environment variables above
- [Troubleshooting](Troubleshooting) — symptom-first answers when sync stops

---

SkimMail · skimmail@base101.app · 2026-09-15 · commit `4e7fdbd`
