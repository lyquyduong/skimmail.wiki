**English** · [Tiếng Việt](Gmail-or-Outlook-sign-in-choice-vi) · [中文](Gmail-or-Outlook-sign-in-choice-zh)

# Gmail or Outlook: app password or OAuth

Connecting a Gmail or Outlook mailbox to SkimMail always comes down to one of
two credentials: an **app password** (a second password, just for IMAP), or
**signing in with Google/Microsoft** (OAuth2, the same "Continue with
Google" style flow other apps use). This page is about *which one to pick*.
For the step-by-step of actually doing either — the scopes, the redirect
URIs, the traps — see [Accounts](Feature-Accounts).

Do not assume OAuth is the safer choice by default. For a single-operator
Gmail instance, an app password is usually the better trade: it takes two
minutes, needs no registration with Google, and is just as revocable as an
OAuth grant. Read the comparison below before you pick.

## The short answer

| Your mailbox | Use | Because |
|---|---|---|
| Gmail or Google Workspace, app passwords allowed | **App password** | Two clicks, no Google Cloud project, revocable on its own |
| Gmail or Google Workspace, admin has blocked app passwords | **OAuth** | The app-password path is closed to you |
| Outlook.com, Hotmail, or Live.com (personal Microsoft account) | **OAuth — your only option** | Microsoft issues no app passwords for personal accounts at all |
| Microsoft 365 work or school account, app passwords allowed | **App password** | Simplest, if your admin allows it |
| Microsoft 365 work or school account, app passwords blocked | **OAuth** | Your only option |
| Any other IMAP server (your own domain, a different host) | Whatever credential that server gives you | SkimMail's OAuth only covers Google and Microsoft |

If you just want the answer and nothing else:

- **Personal Gmail, no admin involved** — turn on 2-Step Verification, generate
  an app password, done in two minutes. Skip everything about OAuth below.
- **Outlook.com, Hotmail or Live.com** — you have no choice. Go straight to
  OAuth, and read "What OAuth costs you" first so nothing surprises you.
- **A work or school Google/Microsoft account** — ask whoever administers it
  whether app passwords are allowed before you do anything else. That answer
  decides this for you.

## What OAuth costs you before you start

This is the part that catches people two steps in, so it goes here rather
than at the bottom. Before an OAuth "Continue with Google/Microsoft" button
does anything useful, the **operator** (you) has to:

- **Register your own OAuth application** with Google or Microsoft. SkimMail
  ships no shared client of its own — see the "You bring the OAuth
  application" section on [Accounts](Feature-Accounts) for why, and
  [Register the OAuth application](Register-the-OAuth-application) for the
  exact, console-by-console steps.
- **Register two redirect URIs** on that application, not one — one for a
  server with a public address, one for a server without.
- **For Google specifically: move the app out of "Testing" and into
  "In production"**, or its sign-ins stop working every seven days. The
  cost of doing that is an "unverified app" warning at consent, which is
  normal and not a misconfiguration.

None of this exists on the app-password path. If that sounds like more setup
than you want, it usually is more than a single Gmail account needs — see
the next section.

## Gmail and Google Workspace

### App password

Still works. Google retired "less secure apps" sign-in on 2025-03-14, but an
app password is a different mechanism and was not affected by that change.

- Turn on **2-Step Verification** on the Google account first — app passwords
  are not offered without it.
- Generate one from the Google account's own security settings. Two clicks
  once 2-Step Verification is on.
- No Google Cloud project, no consent screen, no verification, and none of
  the seven-day trap described below.
- What you are storing is a credential that can open the whole mailbox over
  IMAP — the same as any IMAP password. It is revocable from the Google
  account page on its own, without touching the main account password.
- In SkimMail, add it as an ordinary **IMAP account**: host `imap.gmail.com`,
  port `993`, security `tls`, username your Gmail address, password the app
  password. See "Adding an IMAP account" on [Accounts](Feature-Accounts).

### OAuth

Worth it when a Workspace admin has disabled app passwords for your
organization, or when you would rather not store a password that opens the
whole account at all. It is not "more secure, obviously" for a
single-operator instance — it trades a password you control for an
application you now have to register, maintain, and keep out of "Testing"
mode. See "Adding a Gmail or Outlook account (OAuth)" on
[Accounts](Feature-Accounts) for the scopes, the redirect URIs, and the two
traps (the seven-day rule and the normal "unverified app" warning).

**Status:** Gmail via OAuth was verified working end-to-end on 2026-09-17 —
a real Google Cloud client, a real mailbox, folders listed and messages
synced. This path has been exercised, not just built.

## Outlook.com, Hotmail, and Microsoft 365

### Personal accounts — OAuth only, no choice to make

If your address ends in `@outlook.com`, `@hotmail.com` or `@live.com`,
Microsoft does not issue app passwords for it at all, and basic
authentication for these accounts has been switched off permanently. OAuth
is not the recommended path here — it is the *only* path. There is nothing
to decide.

### Work or school accounts — check with your admin

A Microsoft 365 work or school account can still have app passwords, but an
organization's admin can and often does turn them off. If they are allowed,
an app password is the simpler route, the same trade-off as Gmail's. If they
are blocked, OAuth is your only option.

**Status, stated plainly:** Microsoft OAuth was connected for the first time
on 2026-09-18 — a **personal** Outlook account, a real app registration,
thirteen folders listed and mail synced. Before that date nobody on this
project had watched any of it work, and the personal-account path above is
the only Microsoft case that has been watched. A Microsoft 365 **work or
school** account is still documentation rather than experience: it is a
different registration, under an administrator who can block the app. The
personal account's first renewal has been watched and came through cleanly;
nothing beyond the first few hours has. If you connect an Outlook or
Microsoft 365 mailbox, a report of what happened is genuinely useful.

## If you already connected a mailbox before 1.18.0

Gmail and Outlook OAuth sign-ins made before 1.18.0 were granted under the
wrong permissions — ones meant for each provider's web API rather than for
IMAP — and cannot be upgraded in place. If you connected either mailbox on
an earlier version, you need to reconnect it once. See "Re-authenticating"
on [Accounts](Feature-Accounts); it is the same button, and it does the
right thing.

## What this page does not cover

The full scope tables, both redirect URIs, the seven-day trap, re-connecting
after an expired grant, and what happens when a shared OAuth client would
have to exist but doesn't — all of that is the *procedure*, and it lives on
[Accounts](Feature-Accounts), not here.

## See also

- [Accounts](Feature-Accounts) — the full setup procedure for IMAP and OAuth
  accounts, including scopes, redirect URIs, and re-authenticating
- [Register the OAuth application](Register-the-OAuth-application) — the
  console-by-console steps at Google and Microsoft
- [Configuration](Configuration) — the `GOOGLE_CLIENT_ID` / `MICROSOFT_CLIENT_ID`
  environment variables and `BASE_URL`
- [Security](Security) — what SkimMail does and does not protect against once
  a mailbox is connected

---

SkimMail · skimmail@base101.app · 2026-09-18 · commit `f525934`
