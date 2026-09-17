**English** · [Tiếng Việt](Feature-Unsubscribe-shortlist-vi) · [中文](Feature-Unsubscribe-shortlist-zh)

# Unsubscribe shortlist

A short, ranked list of the bulk senders whose mail you keep not reading —
built entirely from mail already on your server, with no model call, no API key
and no request to anyone until you press a button. Rebuilt on the
`List-Unsubscribe` header in **1.15.0**.

## What this solves

Most inbox noise comes from a handful of senders you once agreed to and have
not opened since. Finding them by hand means sorting your own mail by a
statistic you cannot see. This screen computes that statistic — the share of a
sender's mail you leave unread — and shows you the worst twenty.

It is also careful about *which* senders it will suggest cutting. Until 1.14.0
the selection used SkimMail's own `newsletter` bundle, which is assigned per
message from keywords: measured against a real database, one sender scattered 6
messages into `newsletter` and 63 into `primary`, so the shortlist returned one
row while four obvious candidates sat elsewhere. Dropping the filter entirely
was worse — the unfiltered list was led by 451 messages from
`no-reply@accounts.google.com`, and offering to unsubscribe from
account-security mail is a harm, not a miss. `List-Unsubscribe` is the sender's
own RFC-level statement that a message is bulk mail, which is the line both
attempts were reaching for.

## Where it is

Two entry points, both in the main app:

- **Command palette** — press <kbd>⌘K</kbd> and type `unsubscribe` (or
  `newsletter`, `bulk`, `cleanup`).
- **The Newsletters bundle filter** — when the shortlist is not empty, a chip
  appears beside the filter row: *"N senders worth cutting · M unread"*. It
  says *senders*, not *these senders*: since 1.15.0 the shortlist selects on
  the header rather than on the bundle, so the senders it names are not
  necessarily the ones filtered on screen.

Reading the shortlist is **viewer** level. Both of its actions — unsubscribe
and mute — are **operator**.

The feature is **not behind a flag**. It lived behind the AI flag for eleven
releases because the code happened to be filed alongside the AI features, not
because it needs a model; that invisibility is the only reason a working
feature went unused.

## How a sender gets on the list

A sender qualifies when, across the accounts **you** own:

- at least one of its messages carries a **non-empty `List-Unsubscribe`
  header**;
- it has sent **3 or more** messages; and
- **2 or more** of them are unread;
- and you have **not muted** it already.

Senders are grouped by lowercased address, ranked by unread count and then by
total, and the list is capped at **20**. Each row shows the address, `N unread
of M`, and a bar drawing the unread share — which is the whole argument for
cutting that sender, drawn rather than implied.

**Before 1.17.0, grouping compared the wrong string.** The query grouped by
the whole `From` line, not the address inside it, so one sender who had ever
changed their display name — *Weekly Digest*, then *Shop Weekly*, then *Shop
Weekly Deals* — counted as three separate, smaller senders instead of one. On
a real mailbox measured while fixing this, one domain came apart into
nineteen groups across 59 messages, each too small to cross the 3-message
bar. Fixed in 1.17.0 (SKIMMAIL-189): grouping is now on the address, which
does not change with a display name.

The `List-Unsubscribe` header is read **during sync**, from 1.15.0 onward. Mail
cached by an older version carries no such signal until a sync sees it again,
and mail older than the account's sync window never will. That is why an empty
list is not proof of a clean inbox, and why the screen says which of those
cases it is in.

There is a third case, closed in **1.16.1**: a row whose message is already
gone from the server is never re-listed either, so it used to sit here looking
exactly like mail sync had simply not gotten around to examining. Since
1.16.1, [sync](Feature-Sync-health#removing-mail-the-server-no-longer-has)
removes that row on its own next pass instead, and it drops out of this
screen's counts along with it — not because you unsubscribed or muted
anything.

## The two actions, and why they are not the same

They sit side by side with equal weight, and the difference is the single most
important thing on this page.

**Unsubscribe** asks the server to open the newest message from that sender,
read its **live** `List-Unsubscribe` and `List-Unsubscribe-Post` headers from
your mail provider, and act on them. Four outcomes, plus a failure:

| Result | What happened |
|---|---|
| **Unsubscribed** | the sender supports RFC 8058 one-click and accepted a `POST` |
| **Opened the sender's page** | there is an `https` link but no one-click; it opens in a new tab for you to finish |
| **Opened an unsubscribe email** | only a `mailto:` was offered; the draft opens for you to send |
| **No unsubscribe offered** | the message has no usable header — muting is the only way to stop it |
| **The request failed** | nothing was sent; you can mute instead |

**Mute** writes a local flag on the sender. Nothing leaves your server, it
takes effect immediately, and the sender's mail stops appearing in your inbox
lists.

**Before 1.17.0, neither half of this worked once a sender's `From` carried a
display name — which is nearly all of them.** The "already muted" check, and
the lookup for a cached unsubscribe URL, both compared the address on the
sender record against the *whole* `From` line, which could never match. A
sender you had already muted kept being offered on your next visit here, and
a URL SkimMail had discovered and cached for a sender was never found again.
Both are fixed in 1.17.0 (SKIMMAIL-189).

**Unsubscribing tells the sender your address is live and monitored.** For a
legitimate newsletter that is fine and it is the cleaner outcome. For a
spam-adjacent sender it is a confirmation you cannot take back, and **mute is
the correct choice** — the modal says so above the rows.

One detail worth having right if you route accounts through proxies: reading
the headers uses **that account's own connection**, so it goes through the
account's egress. The one-click `POST` that follows is sent by the server
**from its own address**, through an SSRF-hardened client that refuses private,
loopback, link-local and cloud-metadata addresses — it does not travel through
the account's egress. See
[Connections and per-account egress](Feature-Connections).

Whenever an unsubscribe URL is discovered it is **cached on the sender record**
so there is a history of what you acted on. That cache is written only *after*
a successful lookup, so it is history and never a capability: a sender you have
never unsubscribed from has an empty one, and no button is gated on it.

## When the list is empty

An empty list is this screen's **primary** state, and there are four different
reasons for it. They are not interchangeable, and until 1.15.0 all of them —
plus a failed request — printed one cheerful line congratulating you.

| What it says | What it means | What to do |
|---|---|---|
| **Nothing is synced yet** | there is no mail on this machine at all | add an account and sync |
| **N bulk senders, none worth cutting yet** | bulk mail exists; none crossed the 3-messages / 2-unread bar | nothing — this is a real answer |
| **None of your mail has been checked yet** | mail is stored, but no sync has read a `List-Unsubscribe` header from it | sync again; mail inside the window will acquire the signal |
| **N messages checked, and none of it is bulk mail** | SkimMail looked and no sender offers an unsubscribe | nothing; note it covers recent mail only |

There is a fifth, separate state: **Could not load the shortlist.** It is its
own screen with a retry button, and it says plainly that nothing was changed
and nothing was sent to any sender — because this list is built from mail
already stored here and never contacts your provider just to be drawn.

## Limits

| | |
|---|---|
| Available since | 1.15.0 in this form (the screen itself is older) |
| Role | viewer to read · operator to unsubscribe or mute |
| Rows | at most 20 |
| Bar | 3 messages, 2 of them unread |
| Scope | accounts you own |
| Ranking | most unread first, then most total |

- **Muted senders are excluded from the rows but counted as bulk senders.** The
  "N bulk senders" number answers *is there bulk mail here at all*, and a
  sender you already muted is bulk mail you have already dealt with.
- **Muting from this screen only reliably removed a sender starting in
  1.17.0.** Before that the exclusion check could not match a sender with a
  display name, so a muted sender kept reappearing here even though the mute
  itself had taken effect everywhere else.
- **Mail outside the account's sync window is invisible to this feature**, in
  both directions: it is not counted and its header is never read.
- **A sender's count can drop because sync reconciled away a deleted row, not
  because you acted.** Since 1.16.1, mail cleared on another client disappears
  from the cache on its next sync — see
  [Removing mail the server no longer has](Feature-Sync-health#removing-mail-the-server-no-longer-has)
  — and this screen's numbers fall with it.
- **The list does not refresh itself while open.** Reopening it recomputes.
- **A muted row disappears from the list on screen** as soon as you mute it;
  the underlying count changes on the next open.

## What it does not do

- **It does not unsubscribe you automatically, or in bulk.** Every row is one
  deliberate press, and two of the four outcomes finish in your browser, not on
  the server.
- **It does not use AI.** No model, no key, no vendor. It is a database query
  over headers you already have.
- **It does not delete anything.** Unsubscribing does not remove the mail you
  already received, and muting does not either — see
  [Muted and VIP senders](Feature-Muted-and-VIP-senders) for how to undo a mute.
- **It does not verify that an unsubscribe worked.** A one-click POST that
  returns 2xx is reported as accepted; whether the sender honours it is between
  you and them.
- **It does not guess.** A sender with no `List-Unsubscribe` header never
  appears here, however much unread mail it has sent.

## See also

- [Muted and VIP senders](Feature-Muted-and-VIP-senders) — what mute does, and
  where to undo it
- [Connections and per-account egress](Feature-Connections) — which of these
  requests uses an account's egress and which does not
- [Sync and Sync Health](Feature-Sync-health) — the sync that reads the header,
  and the window that bounds it
- [FAQ](FAQ) — shorter answers about newsletters and bundles

---

SkimMail · skimmail@base101.app · 2026-09-17 · commit `97c7846`
