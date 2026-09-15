**English** · [Tiếng Việt](Feature-Backup-and-restore-vi) · [中文](Feature-Backup-and-restore-zh)

# Backup and restore

Since **1.2.0** SkimMail can write its entire state into one portable archive —
accounts, mail, settings, and the master key that decrypts your stored
credentials — and restore it onto any SkimMail server, including one running a
different database engine.

## What this solves

SkimMail stores your mailbox credentials encrypted under a master key that
lives on the server. Copying `skimmail.db` somewhere is therefore not a backup:
without the key it is unreadable, and with the key in a separate place it is a
two-object restore procedure nobody rehearses. On top of that, `pg_dump`,
`mysqldump` and a SQLite file copy are three different procedures for three
engines, and none of them moves between engines.

So the archive is a **logical dump**: every table streamed as JSONL into a
`tar.gz`, one format for SQLite, PostgreSQL and MySQL, restorable across all
three, with the master key inside.

## Where it is

**Settings ▸ Backup**, at **owner** level. Every route in this area is
owner-only — this is the screen that can hand over a copy of everything and the
screen that can erase it.

## What an archive contains

- **Users** (including password hashes) and the whole `settings` table.
- **Accounts**, with their encrypted credential blobs, and **account groups**.
- **Egress endpoints** (proxies, WireGuard configs, relay tokens), encrypted.
- **Mailboxes, messages, attachment records, sync state, tags, snoozes, pins.**
- **Sender flags** — muted, VIP, image decisions, cached unsubscribe URLs.
- **Device tokens**, the **undo log**, the **audit log**, the **body-cache
  index**.
- **`master.key`** as its own entry — without it the encrypted credentials in
  the archive could never be opened again.
- **`manifest.json`**: format version, the app version that wrote it, the
  database dialect, schema migration versions, and a row count per table.

**Cached message bodies and attachment blobs are optional** and **off by
default**. Turn on *Include cached bodies & attachments* if you want them; they
make the archive far larger, and SkimMail re-downloads them from your mail
servers after a restore anyway.

## What an archive does not contain

- **Sessions.** A restore signs everybody out, by design.
- **The `.env` file, systemd units, or anything else outside the database.**
  Your environment-plane configuration is yours to back up — see
  [Configuration](Configuration).
- **Plugins.** They are re-downloaded; see [Operations](Operations).
- **The search index.** Contentless FTS5 cannot be dumped; it is rebuilt from
  the restored messages.
- **Schema migration rows.** The versions are recorded in the manifest instead.
- **Detected OTP codes.** Only the boolean flag is ever stored, so there is
  nothing to leak here.

## Encryption, and the one thing you must not lose

Give the archive a password and it is wrapped in SkimMail's chunked
AES-256-GCM container and named `.skimbak`. Leave the password blank and you get
a plain `.tar.gz` — **with your master key inside it**, which means anyone
holding that file can read your account passwords. The screen says so, and it
is the one warning on this page worth taking literally.

A password is **mandatory** for an S3 destination: archives are encrypted
before they leave the server, and a scheduled cloud backup with no password is
refused rather than uploaded.

There is no password recovery. The password is not stored anywhere except, in
encrypted form, in your own instance's settings for the *scheduled* backup — if
you lose the password and the instance together, the archives are unopenable.
Keep it where you keep the rest of your recovery material.

## Downloading a backup by hand

**Settings ▸ Backup ▸ Manual backup ▸ Download Backup.** The archive is built
and streamed to your browser; nothing is written to the server's backup
destination. The file is named
`skimmail-backup-YYYYMMDD-HHMMSS.skimbak` (or `.tar.gz` without a password).

The dump runs inside a consistent read snapshot, so a backup taken while mail
is arriving is internally consistent. On SQLite it opens a second, read-only
connection to avoid blocking everything else; on PostgreSQL and MySQL it uses a
read-only repeatable-read transaction.

If the stream is interrupted mid-download, the resulting file **cannot** be
restored — the container's final-chunk marker and the gzip trailer are both
missing, so it is rejected on import rather than half-applied.

## Scheduled backups

**Settings ▸ Backup ▸ Automatic backup.** Pick a destination, an interval and
how many copies to keep.

- **Destinations**: a **local folder** on the server (mount a synced or cloud
  folder there and the archives go wherever that folder goes), or any
  **S3-compatible** bucket — endpoint, bucket, region, access key, secret key,
  optional path-style, and a prefix that defaults to `skimmail-backups/`.
- **Interval**: 6 h, 12 h, daily or weekly. Anything else you submit is snapped
  to the nearest of those.
- **Keep last**: 1–365. After each successful upload, older archives **at that
  destination** are deleted down to the limit.
- **Test destination** probes reachability and reports the round trip before
  you rely on it.
- **Run backup now** runs the same job immediately, to the saved destination.

The scheduler wakes 5 minutes after boot and then every 15 minutes, and runs a
backup when one is due; settings are re-read each tick, so changing the
interval needs no restart. A failed run also stamps the last-run record, so a
persistently broken destination retries once per interval rather than every
tick. The result — success or failure, size, and which trigger — is shown on
the page and written to the audit log.

Only files whose names start with `skimmail-backup-` are ever listed or
deleted, so pointing the destination at a folder that holds other things is
safe.

## Restoring

**Settings ▸ Backup ▸ Import Backup**, then drop or browse for a `.skimbak` or
`.tar.gz` file and confirm. **This replaces everything**: every account,
message and setting on the server is overwritten and everyone is signed out.

What happens, in order: the archive is validated up front (container magic,
password, manifest and column compatibility) — and if any of that fails,
**nothing has changed yet**. Then the sync daemon stops, the tables are wiped
and reloaded inside a single transaction, every encrypted secret is re-encrypted
from the archive's master key to this server's key, blobs are written if the
archive carries them, the search index is rebuilt, and the sync daemon restarts.
Progress is reported as `wipe → insert → blobs → finalize`.

Three failures are reported distinctly, because they need different answers:
**wrong password**, **not a SkimMail archive (or corrupted)**, and **made by a
newer SkimMail — update this server first**. An archive whose manifest mentions
a table or column this build does not know is refused as too new rather than
partially restored.

One thing to be ready for: if the archive carries **no credential** — a backup
taken before the instance was ever claimed — the instance is unclaimed again
afterwards. SkimMail mints a fresh claim code and prints it to the log rather
than locking you out. See [Security](Security).

## Verifying a restore

A backup you have never restored is a hypothesis. The cheapest way to test it:

1. Start a **second, empty** SkimMail instance with its own `DATA_DIR` —
   a container with a scratch volume is enough.
2. Claim it, then import the archive.
3. Check the four things that actually matter: your **accounts** are listed;
   **Settings ▸ Connections** still shows your egress endpoints and their
   secrets are marked as stored; a **message list** loads; and a **sign-in**
   works with the credentials from the archive, not the ones you just created.
4. Stop and delete the test instance.

Do not test a restore by importing into your live instance. The restore wipes
first and there is no undo.

## Limits

| | |
|---|---|
| Available since | 1.2.0 |
| Role | owner |
| Destinations | local folder, S3-compatible |
| Intervals | 6 h · 12 h · daily · weekly |
| Retention | keep last 1–365 |
| Upload cap on import | 10 GiB |
| Concurrency | one backup **or** restore at a time, instance-wide |

- **Blobs travel with their index or not at all.** The body-cache index table
  is always in the archive, so bytes restored without it could never be
  accounted for or evicted.
- **The S3 backup destination never carries at-rest encryption keys.** Sealing
  an archive a second time with a key derived from *this* instance's master key
  would make it restorable only on the instance you are trying to recover from.
- **S3 is compiled into the official binaries and container images.** If you
  built your own without the `s3` build tag, the destination reports that it is
  not available — mount the bucket and use a local folder instead.

## What it does not do

- **It is not continuous or incremental.** Every run writes a whole new
  archive; there are no deltas and no point-in-time recovery.
- **It does not back up your host.** Environment variables, TLS certificates,
  reverse-proxy configuration and the plugin directory are outside its scope.
- **It cannot restore one account, one mailbox or one message.** Restore is
  all-or-nothing.
- **It does not verify itself.** Nothing reads an archive back after writing
  it; step 1 of "Verifying a restore" is a job for you.
- **It is not mail archival.** Restoring gives you SkimMail's cached copy of
  your mail, which is bounded by each account's sync window — not your mail
  provider's full history.

## See also

- [Operations](Operations) — where backup sits among the other operational
  routines
- [Configuration](Configuration) — the environment plane, which no archive
  carries
- [Security](Security) — encryption at rest, the master key, and the claim code
- [Users and roles](Users-and-roles) — why this area is owner-only

---

SkimMail · skimmail@base101.app · 2026-09-14 · commit `76610cb`
