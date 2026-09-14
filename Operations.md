**English** · [Tiếng Việt](Operations-vi) · [中文](Operations-zh)

# Operations

Running SkimMail after it is installed: keeping the data safe, seeing what it
is doing, updating it, and understanding what it does on disk without being
asked.

Every screen named here is one that actually exists in the shipped build. Where
something has no screen yet, this page says so and gives the command instead.

## Where everything lives

One directory, `DATA_DIR` — `/var/lib/skimmail` for the apt package:

| Path | What it is |
| --- | --- |
| `skimmail.db` | The database: accounts, message headers, rules, settings |
| `blobs/` | Cached message bodies (see [Message body cache](Feature-Message-body-cache)) |
| `master.key` | The key every stored account password is encrypted with |
| `plugins/` | Runtime plugins, downloaded on demand |

**Losing `master.key` is not recoverable.** Every account password in the
database is encrypted with it, and from 1.11.0 so are the cached message
bodies. A database without its key is not a degraded instance — it is an
unreadable one. Any backup that is worth having contains both, and a backup of
`skimmail.db` alone is worth almost nothing.

The reverse is also true, and it is the part people get wrong when tidying up:
deleting `master.key` while keeping the database is the worst of the three
possible states. Remove all of `DATA_DIR` or none of it.

## Backup and restore

**Settings ▸ Backup.** A backup is a single archive containing the database,
the blobs, and the master key. Destinations are a local directory or an
S3-compatible bucket. Set a password and the archive is encrypted with it;
leave it blank and it is not.

Restoring replaces the instance: every table is wiped and reloaded, and all
sessions are dropped, so everyone signs in again afterwards. Secrets are
re-encrypted from the archive's key to the destination's key on the way in,
which is what lets an archive restore onto a machine that has never seen the
original master key.

Two things worth knowing before you need them:

- **Archives are never encrypted with the instance's own at-rest key.** If they
  were, an archive would only restore onto the instance that produced it —
  precisely the machine you no longer have. The archive's protection is the
  password you chose.
- **Test the destination before trusting it.** The button beside the
  destination settings does a real round trip against the real bucket.

## Logs

**Settings ▸ Logs.** The level is live-tunable — changing it takes effect
without a restart. File logging with rotation is optional; when it is off, logs
go to the journal:

```
sudo journalctl -u skimmail -f
```

Use `sudo`. Without it you will see an empty or partial journal rather than an
error, which reads like "nothing is happening" when in fact you are not allowed
to see it.

## Updates

**Settings ▸ Updates.** SkimMail checks a release feed and can apply an update
in place. The downloaded binary's minisign signature is verified before
anything is replaced, and **a binary shipped without a verification key stays
notify-only** — it will tell you an update exists and refuse to install it
rather than install something it cannot check.

The apt path is the ordinary one:

```
sudo apt update && sudo apt install --only-upgrade skimmail
```

"Unable to locate package" right after a release almost always means a stale
local index, not a failed publish. Run `sudo apt update` first.

## Plugins

**Settings ▸ Plugins.** Egress and tunnel features ship as runtime plugins
rather than being compiled in, so the base binary stays small. The manager
installs, updates and removes them by reconciling against a signed manifest.

From 1.10.0 that manifest is **signature-checked**: a pinned hash is only as
trustworthy as the document carrying it, and a plugin runs as a child process
with the server's privileges. A missing signature is refused outright —
deleting a file must not be a way to turn a check off.

## Sync health

**Settings ▸ Sync.** Per-account state, the last error, and the consecutive
failure count. An account that fails repeatedly is **auto-stopped** rather than
retried for ever; the board is where you see that and re-enable it.

The stop is deliberate and other features respect it. Background body prefetch,
for example, skips an auto-stopped account entirely and never records its own
failures against that counter — optional background work must not be able to
disable a mailbox that is otherwise healthy.

## What the cache does on its own

Cached message bodies now have a lifecycle. The full description is on
[Message body cache](Feature-Message-body-cache); operationally, three things
happen without you asking:

**One reconciliation pass on the first start of 1.11.0.** It builds the index
for bodies cached by earlier versions and, on filesystem storage, deletes the
orphans they left behind. You will see it once:

```
reconciled body cache store=fs indexed=1843 bytes=284127744 extra=12 deleted=12
```

Exactly once. It records that it has run, so a restart does not repeat it.

**On S3 it counts and stops.** The log line ends `needs_purge=true` and nothing
is deleted, because that bucket may also hold your backup archives and SkimMail
will not guess. Deleting them is a decision you make:

**Settings ▸ Security ▸ Message body cache ▸ Purge unaccounted**, or the same
thing over the API:

```
curl -sS -b cookies -X POST http://localhost:8080/api/settings/cache/purge
```

Owner only, both ways. The button arrived in **1.11.1**; on 1.11.0 the API was
the only route, because the panel shipped inside a Settings tab that is hidden.

**Eviction, continuously.** Above `CACHE_MAX_SIZE_MB` the least recently read
bodies go first; past `BODY_TTL_DAYS` they expire by age. The environment sets
the initial values (see [Configuration](Configuration)); from **1.11.1** the
same two limits are editable in **Settings ▸ Security**, and a value saved
there wins over the environment from then on.

## Removing SkimMail

`apt remove` stops and unregisters the service and **leaves `DATA_DIR`
untouched** — including the master key. So does `apt purge`: there is no
`postremove` script, so nothing automated ever deletes your mail.

Erasing it is manual and irreversible:

```
sudo rm -rf /var/lib/skimmail
sudo userdel skimmail          # optional: the service account
```

Reinstalling without doing that picks up exactly where you left off — nothing
is re-downloaded.

---

**Reference** — [Home](Home) · [Configuration](Configuration) ·
[Security](Security) · [Troubleshooting](Troubleshooting) · [FAQ](FAQ)

---

SkimMail · skimmail@base101.app · 2026-09-13 · commit `59e3951`
