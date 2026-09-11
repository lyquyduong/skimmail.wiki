**English** · [Tiếng Việt](Troubleshooting-vi) · [中文](Troubleshooting-zh)

# Troubleshooting

Real failure modes, each as **symptom → cause → fix**. Nothing on this page
is hypothetical — every entry comes from an actual bug report, a changelog
entry, or a deliberate breaking change that has a right way to respond to it.

## `journalctl -u skimmail` shows nothing

**Symptom.** You run `journalctl -u skimmail | grep 'claim code'` right after
installing the apt package and get no output at all — no error, just
nothing.

**Cause.** `skimmail.service` runs as a dedicated, unprivileged `skimmail`
system user, not as you. Without root, `journalctl` hides other users' units
by default and, instead of the code, prints a hint that you need more
privilege — which is easy to miss if you're specifically grepping for
`'claim code'` and the hint line doesn't contain those words.

**Fix.** Add `sudo`:

```bash
sudo journalctl -u skimmail | grep 'claim code'
```

This was reported often enough against 1.9.1 that every copy of this
instruction shipped by the project — the apt post-install banner,
`/etc/default/skimmail`, and the setup wizard itself — now says `sudo
journalctl` explicitly. If you're following an older guide or a cached page
that doesn't, add `sudo` anyway.

## `skimmail claim-code` can't find your instance

**Symptom.** Running the claim-code command by hand — say, after losing the
code from the log — fails with a permission error, or (more alarmingly)
succeeds and prints a code the running server refuses when you paste it in.

**Cause.** `/etc/default/skimmail` is a systemd `EnvironmentFile`: systemd
reads it and hands those variables to the process *only when systemd itself
starts the unit*. It is never read by an interactively-invoked shell command
— so `sudo -u skimmail skimmail claim-code`, run directly at a prompt, has no
`DATA_DIR` and falls back to the built-in default of `./data`, resolved
against whatever directory your shell happened to be in. Depending on
permissions there, that either fails outright or — the more confusing
outcome — quietly creates a throwaway database *there* and prints a
perfectly well-formed code for an instance that isn't the one actually
running.

**Fix.** Always pass `--data-dir` explicitly for apt installs:

```bash
sudo -u skimmail skimmail --data-dir /var/lib/skimmail claim-code --rotate
```

Since 1.9.1 the command also refuses outright to run against a directory
that holds no master key, so a wrong path now fails with a clear message
instead of the silent-wrong-database outcome described above.

## A mistyped subcommand used to start a second server

**Symptom (1.9.0 and earlier).** You type `skimmail claimcode` (missing the
hyphen) or some other near-miss. Nothing obviously wrong happens at first —
then the *real* server, which was already running, dies with a port-in-use
error, and a new, unfamiliar claim code shows up in the log.

**Cause.** Before 1.9.1, unknown subcommands fell through every `if` in the
command dispatcher with no final `else` — so a typo didn't produce an error,
it fell all the way through to "no command given" and booted a **second,
full SkimMail server** against whatever `./data` resolved to from wherever
you typed the command. That second instance minted its own claim code,
logged it, and then failed to bind the port the real server already held.

**Fix.** Upgrade to **1.9.1 or later**, where an unrecognised subcommand
prints usage and exits with a non-zero status instead of falling through:

```
$ skimmail claimcode
skimmail: unknown command "claimcode"
usage: skimmail [--data-dir <path>] [command]
...
```

If you're still on 1.9.0, the practical mitigation is simply to type
subcommands carefully and check `systemctl status skimmail` (or `docker ps`)
after running one, so a stray second process is obvious immediately rather
than discovered later.

## MySQL install fails inside the first migration

**Symptom.** You point the first-run setup wizard (or `bootstrap.env`) at a
MySQL server. The **Test** button on the database step passes — the
connection opens fine — but the instance then fails to come up, with an
error from somewhere inside the database driver that doesn't mention
migrations, schemas, or anything you configured.

**Cause.** SkimMail's schema migrations ship as files that each contain
**several SQL statements**, and the MySQL driver needs the DSN parameter
`multiStatements=true` to execute more than one statement per call. The
**Test** button only opens a connection and pings it — it never runs a
migration — so a DSN missing that parameter passes Test and then fails the
moment the real migration runs.

**Fix.** As of **1.9.1**, SkimMail sets `multiStatements=true` on every
MySQL DSN itself, whether or not you included it, so this should no longer
happen at all on a current release. If you're troubleshooting a MySQL
install specifically on **1.9.0**, add the parameter to your DSN by hand:

```
mysql://user:pass@tcp(host:3306)/skimmail?multiStatements=true
```

— then upgrade when you can. Separately: MySQL is labelled **Experimental**
in the setup wizard as of 1.9.1. Nothing about it is disabled, but the
per-dialect upsert and full-text-search behaviour on MySQL is still
called out as unfinished, and full-text search does behave differently
there than on SQLite or Postgres.

## S3 "Test destination" fails against a healthy bucket

**Symptom (1.9.0 only).** Settings ▸ Backup is configured with a working
S3-compatible bucket — credentials are correct, the bucket exists and is
reachable — but pressing **Test destination** reports failure anyway.

**Cause.** 1.9.0 added validation of blob storage keys, and the
reachability probe used for **Test** happened to use a literal key name
(`__skimmail_probe__`) that the new validation rule itself rejected for its
leading underscore. The probe's `Stat` call came back with "invalid key"
instead of the expected "not found", and the button reported that as a
failed test — against a bucket that was never actually unreachable.

**Fix.** Upgrade to **1.9.1**, which uses a dedicated probe key
(`blob.ProbeKey`) chosen to pass the same validation rule it's meant to be
tested against. There is nothing to configure differently on your end — the
bucket was fine the whole time.

## An account shows "Degraded"

**Symptom.** An account that was working stops syncing and shows
**Degraded** in Settings ▸ Accounts or the Sync Health board, and mail stops
arriving for it.

**Cause — almost always deliberate, since 1.8.0.** If that account (directly,
or via its group) is assigned to a proxy, WireGuard tunnel or relay, and that
egress is switched **off** — or deleted, or its configuration breaks — the
account does **not** fall back to a direct connection. It fails closed: the
sync attempt errors with something like `egress N is disabled`, the error is
recorded, and the account shows Degraded until the egress comes back or you
change what the account uses.

This is a deliberate, breaking behaviour change from **1.8.0**. Before it, an
account whose proxy/VPN was turned off silently started connecting *directly*
— meaning your mail server would suddenly see the account's traffic coming
from your home or server IP instead of the tunnel it was supposed to go
through, with nothing telling you that had happened. Degraded is the
visible, noisy version of exactly the failure a proxy or tunnel exists to
prevent.

**Fix.** Decide on purpose:

- If the egress should come back, re-enable it (or fix its configuration) in
  Settings ▸ Connections — the account resumes automatically.
- If you actually want this account to connect directly, open the account
  and set its connection to **Direct** yourself. SkimMail will never make
  that choice for you silently.

## An image stays broken after you press Show images

**Symptom.** You press **Show images** and some or all of the pictures render
as the browser's broken-image mark.

**Cause.** That mark is deliberate — SkimMail never answers with a blank
pixel, because a blank pixel is indistinguishable from a tracking pixel that
loaded successfully. Something refused the image, and the usual candidates
are:

- **The format.** Only PNG, JPEG, GIF, WebP, BMP and ICO are served. **SVG is
  always refused** (it is a document that can carry a script), and **AVIF is
  refused** because Go's content sniffer cannot recognise it — allowing it
  would mean trusting the sender's own label.
- **The size or the time.** Over 5 MiB, or slower than 10 seconds.
- **The address is inside your network.** Loopback, private, link-local and
  metadata addresses are refused even when you asked for the image.
- **The egress.** The image is fetched through that account's own egress. If
  that path is down the fetch fails; and if the egress is an HTTP proxy that
  refuses CONNECT on port 80, plain-`http://` images cannot be fetched through
  it at all.
- **Beyond the 200th image** in one message, or an image referenced with a
  relative address or embedded in the message (`cid:`) — those are withheld
  and never shown.

**Fix.** For a format refusal there is nothing to configure; the image is not
coming. For anything else, check that account's connection in Settings ▸
Connections, and read
[Remote images in mail](Feature-Remote-images) for the full list of limits.

## Disk usage does not drop after upgrading to 1.11.0

**Symptom.** 1.11.0 says it garbage-collects cached message bodies, but the
data directory or the bucket is exactly as large as before.

**Cause.** Two different reasons, depending on your storage engine:

- **On S3, nothing is ever deleted automatically.** The one-time pass on the
  first start of 1.11.0 counts objects that no message accounts for and stops
  there, because that bucket may also hold your backup archives. The startup
  log line ends with `needs_purge=true`.
- **On the filesystem, orphans are deleted** by that same one-time pass, but
  the *size ceiling* is enforced lazily: a pass rides an ordinary request
  after roughly 64 MiB of new bodies have been cached. An idle instance
  therefore stays over the ceiling until somebody opens some mail.

**Fix.** On S3, and only once you are sure the bucket holds nothing but
SkimMail's cache, call the manual purge — it is owner-only and API-only in
1.11.0:

```bash
curl -sS -b /tmp/skim.cookies -X POST http://localhost:8080/api/settings/cache/purge
```

On the filesystem, read the startup log for the `reconciled body cache` line
before assuming nothing happened. Details for both:
[Message body cache](Feature-Message-body-cache).

## Bonus: two more, closely related

**Restoring a backup asks for a claim code again.** A backup that carries no
credential — or restoring onto a fresh target — puts the instance back into
first-run state, and a fresh claim code is minted and printed to the log
automatically as part of the restore. This is intentional: an older release
treated "the code was already spent" as "already claimed", which let anyone
finish setup on a freshly-restored instance with no code at all. Read the new
code the same way as a first install (see [Installation](Installation)).

**Server refuses to start with "database is locked".** This means
`KEY_PROVIDER=passphrase` is set but the unlock secret is missing or wrong —
check `SKIMMAIL_UNLOCK_PASSPHRASE` / `SKIMMAIL_UNLOCK_PASSPHRASE_FILE`, or run
`skimmail rekey` if you need to set a new one. SkimMail refuses to start
rather than run without being able to decrypt its own credentials — see
[Security](Security) for what `KEY_PROVIDER` actually protects.

---

SkimMail · skimmail@base101.app · 2026-09-11 · commit `71b2b21`
