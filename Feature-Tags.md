**English** · [Tiếng Việt](Feature-Tags-vi) · [中文](Feature-Tags-zh)

# Tags

A tag is a single short label SkimMail puts on a message as it arrives, because
one of your rules said so. Click the chip and the list filters to that tag.
Tags landed in **1.4.1**; **1.12.0** fixed four things about them and made
filtering fast on a large mailbox.

## What this solves

Bundles sort mail by what it *is* — newsletter, receipt, notification — and
SkimMail decides that for you. A tag is the other half: a label *you* define,
attached by a condition you wrote, so "anything from the landlord" or "invoices
over the quarter" becomes one click in the toolbar instead of a search you
retype.

## How a message gets a tag

Tags are applied by **rules**, and only by rules. There is no button on a
message that tags it.

1. **Settings ▸ Rules**, add a rule, give it at least one condition.
2. Fill in **Set tag** in that rule's actions.
3. Save. New mail matching the rule arrives carrying the tag.

The tag action is independent of the rule's notification actions — a rule can
tag quietly without sending anything anywhere. See the Rules screen for the
condition types.

Three behaviours to know, because they surprise people:

- **Only newly arrived mail is tagged.** Rules run as a message is inserted
  during a sync. Mail already in your inbox when you write the rule is not
  revisited, and there is no "apply to existing mail" button.
- **Only mail less than 48 hours old is evaluated at all.** A first sync that
  backfills months of history does not run rules over it — otherwise writing one
  rule would fire hundreds of notifications about mail from last spring.
- **One tag per message, first match wins.** If two rules would both tag a
  message, the first matching rule in order sets the tag and the others do not
  overwrite it. The column holds one value; tags do not stack.

## Filtering by tag

Click a tag chip on any message row. The toolbar shows the tag as a chip in the
same colour, and the list narrows to messages carrying it. Click the `✕` on the
toolbar chip to clear the filter.

If the filter matches nothing, you get an empty state that says so — "Nothing
tagged *X*" — and offers to clear the filter. **Before 1.12.0 it said "Inbox
zero" and offered a Sync button**, which was both wrong and unhelpful: syncing
could not have produced a match, and your inbox was not empty.

Filtering is also **much faster on a large mailbox since 1.12.0**. Tag filtering
had no database index in any of the three engines from 1.4.1 onward, so every
filter was a full scan of the biggest table you have. The `0015_tag_index`
migration adds one on first start after the upgrade — SQLite, PostgreSQL and
MySQL alike. Nothing is required of you beyond starting the new version.

## Colours

A tag chip takes its colour from the tag's position in the sorted list of tags
currently loaded, cycling through five accents. The same tag therefore keeps the
same colour while you are looking at it, and the toolbar chip always matches the
row chip it came from.

**Before 1.12.0 every chip was the same shade of violet**, despite the 1.4.1
release notes promising otherwise.

Two consequences of deriving the colour from position rather than from the name:

- With more than five distinct tags on screen, two of them share a colour.
- A tag's colour can change between views, because the set of tags loaded is
  different. The colour is a scanning aid, not an identity.

## Limits

| | |
|---|---|
| Tags per message | 1 |
| Tag name length | 40 characters |
| Applied by | rules only, on arrival |
| Evaluated for mail newer than | 48 hours |
| Chip colours | 5, by position |
| Available since | 1.4.1 (index 1.12.0) |

**The length limit counts characters, not bytes, since 1.12.0.** It always read
40, but it measured storage — so the same cap allowed about 40 Latin letters,
roughly 20 Vietnamese ones, and only about 13 Chinese or Japanese characters. A
tag written in CJK was cut short for a reason nothing in the interface
explained. It counts characters now, and 40 means 40 in every language.

## What it does not do

- **It does not tag mail retroactively.** Writing a rule today does nothing to
  the mail already sitting in your inbox.
- **It does not stack.** A message has one tag or none.
- **It is not editable on the message.** A tag comes from a rule; to change it,
  change the rule — which affects future mail, not past mail.
- **It does not reach your mail server.** A tag is SkimMail's own column. It is
  never written to IMAP, and no other client will see it. For the reverse
  direction — tags set in *another* client, shown here read-only — see
  [Server keywords](Feature-Server-keywords).
- **It is not masked by screenshot-safe mode.** A tag is a word you wrote, so it
  is left as it is; check your tags before you capture. See
  [Screenshot-safe mode](Feature-Screenshot-safe-mode).

## See also

- [Server keywords](Feature-Server-keywords) — the other kind of chip, read-only
  and set elsewhere
- [Screenshot-safe mode](Feature-Screenshot-safe-mode) — what it does and does
  not substitute
- [Operations](Operations) — backups, in case a rule tags something you would
  rather it had not

---

SkimMail · skimmail@base101.app · 2026-09-13 · commit `59e3951`
