**English** · [Tiếng Việt](Users-and-roles-vi) · [中文](Users-and-roles-zh)

# Users and roles

Since **1.10.0**, `AUTH_MODE=users` means what it says: each account owns its
own mailboxes and cannot see anyone else's.

That is worth stating bluntly because it was not true before. On **1.9.1 and
earlier**, `AUTH_MODE=users` gave you separate sign-ins over a single shared
instance — a second person could read every mailbox, delete any account and
download the audit log. If you are running an older version with more than one
sign-in, treat every user as a full administrator until you upgrade.

Everything on this page is done from a shell on the host. There is no Users
screen; that belongs to a later release. The reasoning is that a permission
model should be exercised before it gets a UI, and host access is already the
right bar for creating accounts.

## Do you need any of this?

Only if you run `AUTH_MODE=users`.

| Mode | Who exists |
|---|---|
| `passphrase` (default) | One implicit owner. One shared passphrase. No rows in the users table, nothing to manage. |
| `none` | No authentication at all. Everyone is the owner. |
| `users` | Named accounts with roles — this page. |

Switch an existing instance with `skimmail config set auth.mode users`. See
[Configuration](Configuration) for the three configuration planes and which
settings the environment can lock.

> **Upgrading with 2FA already enrolled?** Read the 2FA note under
> [Gotchas](#gotchas) before you upgrade. It is a fix, but it can surprise you.

## The three roles

| | `owner` | `operator` | `viewer` |
|---|---|---|---|
| Read their own mail | ✅ | ✅ | ✅ |
| Own session, passcode, 2FA, push devices | ✅ | ✅ | ✅ |
| Add / edit accounts, run a sync, re-authenticate | ✅ | ✅ | — |
| Act on mail: flag, archive, move, delete, snooze, bulk | ✅ | ✅ | — |
| Groups, rules, notification channels, sender flags | ✅ | ✅ | — |
| See their own muted / VIP list (Settings ▸ Security, 1.13.0) | ✅ | ✅ | ✅ |
| Egress: create and assign proxies, WireGuard, relay | ✅ | ✅ | — |
| Watch the live log | ✅ | ✅ | — |
| Instance configuration (`BASE_URL`, OAuth apps, auth mode) | ✅ | — | — |
| Backup, restore, storage engine, database migration | ✅ | — | — |
| Body-cache limits and cache purge (1.11.0) | ✅ | — | — |
| Remote images on/off for the whole instance (1.11.0) | ✅ | — | — |
| Plugins: install, update, uninstall | ✅ | — | — |
| Licence, updates, remote access (tunnels) | ✅ | — | — |
| Audit log, security settings, log download and truncate | ✅ | — | — |
| **Delete an account** (destroys the mail cached under it) | ✅ | — | — |

The line between `owner` and `operator` is "run the instance, without the
power to destroy or reconfigure it". An operator keeps the mail flowing;
everything with a blast radius, and everything you would use to investigate an
operator, stays with the owner.

Two consequences that surprise people:

- **`operator` can watch the log but not download it.** A live tail is how you
  diagnose a failing sync. A whole log file is a different shape of thing to
  hand out, and truncating one destroys evidence.
- **`operator` cannot delete an account.** Deleting one deletes every message
  cached under it. An operator who needs a mailbox to stop can turn its sync
  off instead.

Roles are **instance-wide**, not per-mailbox. In 1.10.0 an account has exactly
one owner; sharing a single mailbox between two people is not modelled.

## The first user

You do not create the first user with this command. In `users` mode, the very
first sign-in creates the first account and makes it the `owner` — the same
first-run flow as any other mode, gated by the
[claim code](Security#the-claim-code).

If you switched an existing `passphrase` instance to `users` mode, the upgrade
assigns all existing mail, groups, senders and devices to that owner. Nothing
moves between people and nothing is lost.

## The command

```
skimmail --data-dir <path> user <command>
```

`--data-dir` is not optional in practice. The binary **does not read**
`/etc/default/skimmail` — that file is systemd's `EnvironmentFile`, read by
systemd and not by SkimMail — so a bare `skimmail user list` resolves its data
directory to `./data` relative to your shell and will not find your instance.
The packaged path is `/var/lib/skimmail`.

```bash
sudo -u skimmail skimmail --data-dir /var/lib/skimmail user list
```

For Docker, run it inside the container with the data directory the container
uses:

```bash
docker compose exec skimmail skimmail --data-dir /data user list
```

### `list`

```bash
skimmail --data-dir /var/lib/skimmail user list
```

```
ID  USERNAME  ROLE      ACCOUNTS  CREATED
1   alice     owner     4         2026-09-10
2   bob       operator  0         2026-09-10
```

`ACCOUNTS` is how many mailboxes that person owns — the number that decides
whether they can be deleted without leaving mail behind. An instance in
`passphrase` or `none` mode prints `(no users …)`, which is correct: the owner
there is implicit and has no row.

### `add`

```bash
skimmail --data-dir /var/lib/skimmail user add bob --role operator
```

The default role is `viewer`, deliberately: the least surprising thing a new
account can do is read.

A new user starts owning **no mailboxes**, and cannot see anybody else's. Add
accounts while signed in as them.

### `passwd`

```bash
skimmail --data-dir /var/lib/skimmail user passwd bob
```

Existing sessions keep working. Changing a password is not the same act as
revoking access, and treating it as one would sign somebody out of the machine
they are sitting at because they rotated a credential. To end their sessions,
delete the user or have them sign out.

### `role`

```bash
skimmail --data-dir /var/lib/skimmail user role bob viewer
```

**Takes effect at their next sign-in.** A session carries the role it was
minted with. If you need a demotion to apply immediately, change it and then
end their session.

Demoting the only `owner` is refused: an instance with users but no owner
cannot change its own configuration, install a plugin or restore a backup, and
the only way back is a shell on the host.

### `rename`

```bash
skimmail --data-dir /var/lib/skimmail user rename alcie alice
```

Changes only the name used to sign in. Password, role and mailboxes are
untouched, and nobody is signed out.

This exists because of the tier limits below. On Community Edition — one
sign-in — a name mistyped at first login could otherwise not be corrected:
adding the right one hits the limit and deleting the wrong one takes the mail
with it.

### `delete`

```bash
skimmail --data-dir /var/lib/skimmail user delete bob
skimmail --data-dir /var/lib/skimmail user delete bob --reassign-to alice
```

Deleting someone who still owns mailboxes is **refused** unless you say where
those mailboxes should go. An orphaned account would keep syncing — it still
has credentials, and the sync daemon runs outside any user's scope — while
being invisible to every person who could manage it. Mail arriving into a
mailbox nobody can open is worse than either outcome you actually wanted.

`--reassign-to` moves **everything user-owned** together: accounts, groups,
sender flags, push devices and the undo log. Handing over the mailboxes while
losing the organisation around them would be a half-migration.

Two guards:

- Removing the only `owner` **while other users remain** is refused — same
  reason as demotion.
- Removing the **very last user** is allowed. The users table goes empty,
  which is exactly the state the instance bootstrapped from: the next sign-in
  creates the first administrator again.

## How many sign-ins your tier allows

| Tier | Sign-ins |
|---|---|
| Community — free | **1** |
| Sponsor | **3** |
| Pro | unlimited |

Community Edition is one person, which is what it has always effectively been.
Sponsor's three is the smallest number at which the role model means anything:
an owner, an operator and a viewer can all exist at once.

The count is shown in **Settings ▸ License** beside accounts, connections and
storage. In `passphrase` and `none` mode it reads **0 of 1** — the owner there
is implicit and has no row, so nothing is being consumed.

**The limit gates creation only.** An instance that is over it — an expired
licence, a restored backup — keeps every user it has and every mailbox they
own; it simply cannot add another until one is removed or a licence is
applied. Nothing is ever locked away because a licence lapsed. Restoring a
backup is never refused for being over a limit either: recovery is not the
moment to enforce commercial terms.

## Passwords are never a command-line argument

`skimmail user add` and `passwd` read the password from the terminal with echo
off, or from standard input when stdin is not a terminal:

```bash
echo 'correct horse battery staple' \
  | skimmail --data-dir /var/lib/skimmail user add bob --role operator
```

There is deliberately no `--password` flag. A password in `argv` is visible in
`ps` to every other user on the machine and lands in your shell history —
a worse leak than the one this whole feature exists to close.

Echo is suppressed with `stty`. If `stty` is unavailable, SkimMail says so and
what you type is visible; it does not pretend otherwise.

## What a viewer actually cannot reach

Two things worth knowing when you test this:

- **Crossing a user boundary returns "not found", never "forbidden".** Asking
  for somebody else's message gets the same answer as asking for a message
  that does not exist. Refusing a *specific* row would confirm that row
  exists, which is the same information leak one level up.
- **The boundary is enforced in the server, not in the interface.** Settings
  hides the tabs a role cannot use, but hiding is cosmetic — the API answers
  403 whether or not the button was drawn. The reverse also holds, and it is
  the more important half: a feature hidden from the interface in this release
  is still served. Its routes are registered and answer anything that reaches
  the port.
- **A viewer's reads are the ones worth testing.** Both of the worst holes
  closed in 1.13.0 — search and the AI digest — were `viewer`-level GETs, not
  privileged writes. Reading across the boundary needs no role at all if the
  query forgets to ask whose rows it is touching.

## Run 1.14.0 if more than one person signs in

1.10.0 built the boundary and three releases were needed to finish it. Almost
every hole was the same shape: a route that checked the caller's *role* and then
ran a statement that touched rows belonging to somebody else. The last two are a
variation on it worth knowing about — see below.

### Five closed in 1.12.0

| Operation | What it did wrong |
|---|---|
| **Reset groups** | deleted **every user's** groups, instance-wide, and unassigned every account — the statements carried no owner condition at all |
| Snooze a message | could snooze another user's message |
| Pin a message | could pin another user's message |
| Delete a push device | could delete a device registered by another user |
| Split-inbox counts | counted mail belonging to everyone, so the numbers leaked how much mail other people had |

### Six more closed in 1.13.0

These are worse than the 1.12.0 five, because two of them are plain reads that
a `viewer` — the lowest role there is — could perform through a screen the
product ships, and one of them sends mail to a third party.

| Operation | What it did wrong |
|---|---|
| **Search** | returned matches from **every account on the instance**: subjects, sender addresses, preview lines and cached AI summaries. Naming somebody else's account id in the request aimed it at one particular mailbox |
| **The AI "catch me up" digest** | the same flaw, with a bigger consequence: the digest reads the *opening lines of message bodies* and posts them to the instance's AI vendor. One person pressing it sent everybody's unread mail to an LLM |
| **Archive / Move / Delete** | acted on another user's message. The message was moved on their real mail server **before** the ownership check ran; the scoped delete that followed matched nothing, which is not an error, so the caller got `200 OK` and an undo token |
| **AI summaries** | were readable across accounts through the result cache, which answered *before* the ownership check — so the cheap path was the unguarded one |
| **OAuth accounts** | "Sign in with Google/Microsoft" saved the account with no owner at all. It belonged to nobody, disappeared from the account list, and two people connecting the same mailbox overwrote each other's stored token |
| **Muting a sender** | was instance-wide — one person's mute emptied that sender out of everybody's inbox — while the mutes and VIPs you set were written where nothing read them back, which is why Settings never showed them |

The digest needs AI enabled and the digest feature switched on before it runs at
all. That is a smaller population than the others, and it is **not** the same as
"the AI tab is hidden in this release": hiding a tab decides what the interface
draws, not what the server answers. The routes are registered either way.

### Two more closed in 1.14.0

These two are a different shape from the eleven before them. They did not read
another user's rows — they **acted as** another user.

| Operation | What it did wrong |
|---|---|
| **Server-side search** | took the account id straight out of `?account=` and opened *that* account's IMAP connection, using its saved password and its network route, to run the caller's search string against the live mailbox — then wrote the fetched headers into the database. 1.13.0 had already scoped what the route *returns*, so no results came back to the caller; the connection was opened and the rows were written regardless |
| **Test connection** | the same shape on the account's *Test connection* button, where the id comes straight out of the URL path |

Nothing was disclosed to the caller. What happened instead is that somebody
else's credentials were decrypted and used, their network egress was used, their
mailbox was searched, and rows were written in their name. On a shared instance
a `viewer` could do it.

Both had been **correctly flagged by the standing guard test and then waved
through**, because the written exemption beside each one claimed something that
was not true. That is the third time a false exemption has let a defect ship,
and it is why the project now requires an exemption to name the callers it is
claiming for, one by one, instead of saying "the caller".

### What upgrading does to your muted senders

One migration runs on first start of 1.13.0. It re-assigns muted and VIP senders
that were saved without an owner to **the first user on the instance**.

- **Single-user install — the default:** that is simply you. Your mutes keep
  working; nothing to do.
- **Multi-user install:** the original owner was never recorded and cannot be
  recovered, so every stranded mute and VIP lands on the first user. Open
  **Settings ▸ Security** and review the list if it looks unfamiliar; each entry
  has an undo button.

Without this step the release would have read as "1.13.0 un-muted my senders":
the new per-user filter would have matched none of the old rows.

There is one case in which this migration **fails and the instance does not
start**. It is described, with the exact error, under
[Troubleshooting](Troubleshooting).

### What this all means for you

- **If you run a shared instance, upgrade.** There is no configuration that
  mitigates any of the eleven on an older release. Groups already deleted are
  not recoverable except from a [backup](Operations).
- **If you are the only person who signs in — the default — none of it ever
  applied to you.** Every one needed a second user to reach across to. This is
  not a reason to distrust a single-user 1.10.0, 1.11.x or 1.12.0 install.
- **One of them leaves a trace that upgrading does not clean up.** An account
  added through "Sign in with Google/Microsoft" between 1.10.0 and 1.12.0 was
  written with no owner and stays that way after the upgrade — invisible in the
  account list, still synced by the background daemon, and still counted
  against your tier's account limit. 1.13.0 stops new ones being created; it
  does not adopt the old ones. See [Troubleshooting](Troubleshooting).

Each fix has a test that fails if the owner condition is removed, and a separate
sweep checks every function of that shape rather than only the ones found by
hand.

## Gotchas

**2FA may start prompting again after upgrading to 1.10.0.** If you had run
`skimmail config set auth.mode users` on an instance that already had 2FA
enrolled, the enrolment was written under one identity and read back under
another, so the second factor quietly stopped being required. Upgrading
repairs that link. It is a fix, not a regression — but check you still have
your authenticator or your recovery codes **before** you upgrade.

**A role change does not apply to a session already open.** See
[`role`](#role) above.

**`skimmail user` needs the instance's data directory, not its database URL.**
Even on Postgres or MySQL, pass `--data-dir`: that is where the master key
lives, and the database connection string is read from the bootstrap file
inside it.

**Restoring a multi-user archive works again as of 1.10.0.** 1.9.0 refused
those archives on purpose, because restoring one was the only way to create a
second user and a second user could read everything. That is no longer true.

## See also

- [Security](Security) — the claim code, screen lock, encryption at rest, and
  what the authorization boundary does and does not defend against
- [Configuration](Configuration) — `AUTH_MODE` and the three configuration
  planes
- [Troubleshooting](Troubleshooting) — when a command cannot find the instance

---

SkimMail · skimmail@base101.app · 2026-09-14 · commit `37dc713`
