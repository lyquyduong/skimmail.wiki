**English** · [Tiếng Việt](Feature-Accounts-vi) · [中文](Feature-Accounts-zh)

# Accounts

Since **0.1.0**: multi-account IMAP, plus Gmail and Outlook by OAuth. This is
the most basic thing SkimMail does — read several mailboxes from different
providers in one unified inbox — and this page is its reference.

## What this solves

A self-hoster's mail is rarely in one place: a personal Gmail, a work
Outlook, a couple of IMAP mailboxes on a domain you run yourself. SkimMail
connects to each independently, over each account's own network path if you
give it one (see [Connections](Feature-Connections)), and keeps a local,
read-first cache of headers (and optionally bodies — see
[Message body cache](Feature-Message-body-cache)) so the unified inbox is
fast without needing every provider to support the same protocol extensions.

## Where it is

**Settings ▸ Accounts**. Listing accounts is available to every signed-in
user (**viewer** and above); adding, editing, syncing, re-authenticating and
testing a connection are **operator** actions; deleting an account is
**owner**-only. See [Users and roles](Users-and-roles) for what each role
means.

## Adding an IMAP account

Host, port, security (`tls` / `starttls` / `none`), username (defaults to the
email address if left blank) and password, plus two optional per-account
overrides: an egress (which proxy, VPN or relay this account's traffic uses —
see [Connections](Feature-Connections)) and a sync depth in days.

**Adding one is a real connection test, not just a form save.** SkimMail
dials the server and lists its mailboxes before the account is ever written
to the database — through the assigned egress if you picked one, so a
misconfigured proxy is caught immediately rather than surfacing later as a
silent sync failure. A failed validation refuses to save the account at all.

## Adding a Gmail or Outlook account (OAuth)

**SkimMail ships no shared OAuth client of its own.** To offer the "Connect
Gmail" or "Connect Outlook" button at all, the operator must first register
their own OAuth application — a Google Cloud project requesting the
`gmail.modify` scope, or an Azure AD app requesting Microsoft Graph
`Mail.ReadWrite` — and set its client id and secret as environment variables
(`GOOGLE_CLIENT_ID`/`GOOGLE_CLIENT_SECRET` or
`MICROSOFT_CLIENT_ID`/`MICROSOFT_CLIENT_SECRET`, both env-only — see
[Configuration](Configuration)). Without both values set for a provider, that
provider's connect button is refused (`oauth_not_configured`) rather than
shown broken.

Once configured, connecting redirects to the provider's own consent screen,
exchanges the returned code for a token, and stores the token encrypted under
the master key. **`BASE_URL` has to be set correctly for this to work in
production**: the provider redirects back to an exact, pre-registered
callback URL, and the only fallback SkimMail has when `BASE_URL` is unset is
a `localhost` guess that will not match a callback registered for a real
domain.

## Editing an account

Each field is patched independently — a request that omits a field leaves it
unchanged, it is never reset to a default. What you can change after
creation: display name, group membership (see
[Account groups](Feature-Groups)), egress assignment, bind address, sync
depth, and pausing or resuming that account's own sync (which also clears an
auto-stop, the same as a successful re-auth does).

## Re-authenticating

**IMAP accounts** have a **Re-authenticate** action that takes a new password,
re-validates it the same way adding an account does, and — if the account's
sync had been auto-stopped by repeated failures (see
[Sync and Sync Health](Feature-Sync-health)) — resumes it immediately.

**OAuth accounts have no equivalent button.** A Gmail or Outlook token that
has expired or been revoked at the provider is not something you
"re-authenticate" in place; the fix is to remove the account and connect it
again through the consent screen, which is also what mints a fresh token.

## Sync depth: the instance default, then the per-account override

Every account gets its own `sync_depth_days`, and the number it starts with is
the instance default from **Settings ▸ Sync ▸ Default sync depth** (falling
back to the `SYNC_DEPTH_DAYS` environment variable, and to 30 days if neither
is set). Typing a number into the Add Account form overrides it for that
account, because the most specific answer wins.

**Before 1.17.0 that default was ignored.** Account creation hardcoded 30
days, so an operator who chose 90 — or full history — got an account that
synced 30 days anyway, with nothing in the logs and the Settings screen still
showing the number they had picked. If you set that field on an older version
and wondered why nothing changed, that is why.

**Changing the default does not move accounts you already have.** It applies
to accounts created after the change. An existing mailbox keeps the number on
its own row, which is deliberate: a window you chose for one account should
not be rewritten because the instance default moved later. To change one, edit
that account.

## Deleting an account

**Owner only**, and it does one thing that matters beyond removing the row:
the account's cached message bodies are condemned for cleanup inside the same
transaction (see [Message body cache](Feature-Message-body-cache)), so a
deleted mailbox does not go on counting against your storage meter forever.
This removes SkimMail's local copy only — the mail itself is untouched on the
provider, and re-adding the same account resyncs everything from IMAP, headers
and all, from scratch.

## Reordering

The order accounts appear in (both the unified list and per-account view) is
a saved `sort_order`, changed by drag-and-drop and persisted with one call —
it is purely a display preference and has no effect on sync or egress.

## Limits

| | |
|---|---|
| Available since | 0.1.0 (IMAP), OAuth added the same release cycle |
| Role | viewer can list; operator can add/edit/sync/reauth/test; owner deletes |
| Tier limits | Community 10 · Sponsor 25 · Pro unlimited — see [Plan and license](Feature-License) |
| Counted | per instance, not per user |
| Providers | any IMAP server; Gmail and Outlook via the operator's own OAuth app |

## What it does not do

- **It offers no shared/default OAuth application.** Gmail and Outlook
  connect buttons stay disabled until the operator registers their own app
  with the provider — this is a real setup step, not a missing feature.
- **Add-account validation checks reachability, not deliverability.**
  SkimMail dials the server and lists mailboxes; it never sends a test
  message, because SkimMail is a read-first reader.
- **Removing an account never touches mail on the provider.** It deletes only
  what SkimMail cached locally.
- **A changed sync depth is not retroactive in the sense of undoing what a
  narrower window already skipped** — it changes the window the next sync
  uses going forward.

## See also

- [Account groups](Feature-Groups) — organizing accounts, and the settings a
  group can hand down to its members
- [Connections](Feature-Connections) — per-account egress (proxy, WireGuard,
  relay) and what happens when the assigned one is disabled or deleted
- [Sync and Sync Health](Feature-Sync-health) — auto-stop, the board, and the
  "Default sync depth" that new accounts start from
- [Plan and license](Feature-License) — the Community/Sponsor/Pro account
  limits
- [Configuration](Configuration) — the OAuth client env vars and `BASE_URL`
- [Users and roles](Users-and-roles) — what viewer/operator/owner can each do
  here

---

SkimMail · skimmail@base101.app · 2026-09-17 · commit `97c7846`
