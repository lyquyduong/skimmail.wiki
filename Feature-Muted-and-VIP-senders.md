**English** · [Tiếng Việt](Feature-Muted-and-VIP-senders-vi) · [中文](Feature-Muted-and-VIP-senders-zh)

# Muted and VIP senders

**Muting** a sender keeps their mail out of your inbox lists without deleting
anything or touching your mail server. **VIP** marks a correspondent as
important. Both are standing decisions about a person rather than about one
message, and since **1.13.0** both are genuinely yours: they apply to your
inbox and nobody else's, they are listed in Settings, and you can take them
back.

Three things changed in 1.13.0, and the third is the reason the first two
matter:

- you can mute the senders of a whole selection at once;
- muted and VIP senders are **listed in Settings ▸ Security**, with a button to
  undo each one;
- muting became **per-user**. Before 1.13.0 one person muting a newsletter hid
  it from everyone on the instance.

## Muting one sender

Open a message and press **Mute** in the reading toolbar. Their mail stops
appearing in your inbox listings from that moment.

VIP is the star-shaped button beside it.

## Muting in bulk

Select messages in the list — hover a row and press the ✓ button that appears
where the date was — then press **Mute sender** in the selection bar.

SkimMail **names the senders and asks first**:

> Mute 4 sender(s) — a@x, b@y, c@z, d@w? Their mail stops reaching your inbox.
> Nothing is deleted.

That confirmation is not politeness. Mute is the only bulk action whose effect
is larger than the selection you are looking at: ten selected messages from four
correspondents silence four correspondents, including their *future* mail. Every
other bulk action does exactly as much as the rows you ticked.

Each message is resolved to its sender on the server, so a message you are not
allowed to see cannot be used to mute anybody. A message whose `From` has no
readable address is counted as a failure and skipped rather than muting an empty
address.

## Seeing and undoing them

**Settings ▸ Security**, below the remote-image controls, lists every sender you
have muted or marked VIP, each with an **unmute** / **un-VIP** button.

Until 1.13.0 there was no such screen. Muting was a one-way door: the API could
list your senders and nothing in the interface ever called it, so the only
record of a decision was that some mail stopped arriving.

The panel is **hidden when the list is empty** — it appears the first time you
mute or VIP somebody, which is also the first time you might want to undo it.

> **Fixed in 1.14.0.** In 1.13.0 the panel's heading and its two buttons
> displayed their internal names — `settings.sendersTitle`,
> `settings.sendersUnmute`, `settings.sendersUnvip` — instead of translated
> labels, in all three interface languages; the list and both buttons worked
> correctly throughout. The translations were missing from *all three* language
> files, which is why the test that compares them against each other stayed
> green; 1.14.0 adds the strings and a third check that catches this class.

## How muting actually filters

- The test is a **case-insensitive substring match on the `From` header**.
  Muting `news@example.com` hides any message whose sender contains that string.
- It applies to the **inbox listings**: the unified inbox, a single account's
  list, a folder's list, the split-inbox bundle counts and the per-group counts.
- It does **not** apply to [search results](Feature-Search), the
  [Starred](Feature-Starred) view, the Snoozed view, or a thread you open
  directly. Muted mail is hidden, not removed, and those surfaces answer the
  question you actually asked.
- **Nothing is deleted, and nothing is sent.** The mail keeps arriving, keeps
  syncing and stays in the cache. Your mail server is not told anything and no
  filter is created there. Unmute and it is all still there.

## Per-user, since 1.13.0

On a multi-user instance before 1.13.0, mute was instance-wide: the filter asked
"is this sender muted?" and never "muted *by whom*?". One person muting a
newsletter emptied it out of everybody's inbox, and to the other users it looked
like mail had stopped arriving.

At the same time — and hiding it — the endpoint that *set* the flag saved it
against the reserved instance id rather than against you, which is why Settings
could never list your senders back. The two defects concealed each other: writes
went where no read looked, and the filter that should have missed them ignored
ownership too.

Both are fixed in 1.13.0. See [Users and roles](Users-and-roles) for the rest of
the per-user repairs in this release.

### What upgrading does to your existing mutes

A migration runs once, on first start of 1.13.0. It **adopts every muted or VIP
sender that has no owner** and gives it to the first user on the instance.

- **On a single-user install — the default — that is simply you.** Your mutes
  keep working and you do not need to set them again. Without this step they
  would have matched nobody, and 1.13.0 would have looked like it un-muted
  everything.
- **On a multi-user install, the original owner was never recorded and cannot be
  recovered.** All of them land on the first user. If your list in Settings ▸
  Security contains senders you do not recognise, that is why — remove them
  there. Adopting is a decision you can undo from the interface; deleting flags
  people deliberately set would not have been.

There is one upgrade case where this migration fails and the server does not
start. It is described, with the exact error and what to do, under
[Troubleshooting](Troubleshooting).

## Limits

| | |
|---|---|
| Available since | mute/VIP long before; per-user, bulk and the list in 1.13.0 |
| Role required to change | `operator` or `owner` |
| Role required to see the list | `viewer` |
| Matching | case-insensitive substring of the `From` header |
| Sync between users | none — each person's list is their own |

- **A `viewer` can see their own list but not change it.** The unmute and un-VIP
  buttons call an `operator` route and will fail for a viewer.
- **There is no wildcard, and no muting a whole domain.** One address at a time.
- **The list shows addresses, not display names.**
- **VIP records the fact and nothing else.** In 1.13.0 nothing reads it: it does
  not change sorting, notification behaviour, rules or the reading pane. Mute is
  the half of this pair that changes what you see.

## What it does not do

- **It does not unsubscribe you.** Muting hides mail that keeps arriving; the
  one-click unsubscribe button in the reading pane is the thing that asks the
  sender to stop.
- **It does not create a server-side filter**, so your phone's mail app still
  shows everything.
- **It does not hide the sender from search.** Deliberately — you searched for
  it.
- **It is not a block list.** SkimMail does not send mail and has no way to
  refuse delivery.

## See also

- [Users and roles](Users-and-roles) — the per-user fixes 1.13.0 shipped
- [Search](Feature-Search) — one of the places a mute does not apply
- [Remote images in mail](Feature-Remote-images) — the other standing per-sender
  decision, kept in the same table but listed separately

---

SkimMail · skimmail@base101.app · 2026-09-14 · commit `37dc713`
