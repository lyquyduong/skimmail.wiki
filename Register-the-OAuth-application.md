**English** · [Tiếng Việt](Register-the-OAuth-application-vi) · [中文](Register-the-OAuth-application-zh)

# Register the OAuth application

Signing in with Google or Microsoft only works once **you** have registered
an application with that provider and given its client id and secret to
SkimMail. SkimMail ships no shared client of its own (see "You bring the
OAuth application" on [Accounts](Feature-Accounts)) — this page is the
console-by-console walkthrough for doing that registration, for both
providers, start to finish.

## Do you even need this?

For most Gmail users, no. An **app password** takes two minutes, needs no
Google Cloud project, and is just as revocable as an OAuth grant. Read
[App password or OAuth?](Gmail-or-Outlook-sign-in-choice) first and come back
here only if that page tells you OAuth is the right (or only) path — which it
always is for Outlook.com, Hotmail and Live.com, since Microsoft issues no
app passwords for personal accounts at all.

## Before you start

You need:

- **For Google:** a Google account. No payment and no special access is
  required to create a Google Cloud project.
- **For Microsoft:** a Microsoft account with access to the Azure portal.
  Registering an application lives in Microsoft Entra ID, which does not
  require a paid Azure subscription — per Microsoft's own documentation, not
  something this project has verified by walking through it (see the warning
  at the top of the Microsoft section below).
- **To know whether `BASE_URL` is set on this instance.** Check
  Settings ▸ About ▸ Setup health, or see [Configuration](Configuration). It
  decides which of the two redirect URIs below you actually need:
  - If `BASE_URL` **is** set, SkimMail offers the ordinary redirect flow and
    you need **both** redirect URIs.
  - If `BASE_URL` **is not** set, only the manual paste flow is offered, and
    you strictly only need the second (loopback) redirect URI. Registering
    both anyway costs nothing and saves a trip back to the console if you set
    `BASE_URL` later.

Both redirect URIs go on the **same single application** — you register one
app per provider, not two.

| Redirect URI | Needed when |
|---|---|
| `<BASE_URL>/api/oauth/callback` | `BASE_URL` is set (the ordinary flow) |
| `http://localhost:8642` | Always (the manual paste flow, for an instance with no public address) |

## Google

### 1. Create or choose a Google Cloud project

Go to [console.cloud.google.com](https://console.cloud.google.com) and
create a new project, or select an existing one you're happy to dedicate to
this. Nothing else in this project needs to be shared with SkimMail.

### 2. Enable the Gmail API

In APIs & Services ▸ Library, find the **Gmail API** and enable it for this
project.

### 3. Configure the OAuth consent screen

This is the screen your mailbox sees when you approve the sign-in. Set:

- **User type.** Choose **External** unless this project belongs to a Google
  Workspace organization and you only ever intend to sign in accounts inside
  that same organization, in which case **Internal** is available and skips
  the verification questions entirely.
- **Scopes.** Add `https://mail.google.com/`,
  `https://www.googleapis.com/auth/userinfo.email`, and `openid` — the exact
  scopes SkimMail requests (see "You bring the OAuth application" on
  [Accounts](Feature-Accounts) for why no narrower scope will do).
- **Publishing status: In production, not Testing.** This is the step
  everyone is tempted to skip, and skipping it is the seven-day trap: see
  below.


### 3b. Fill in the App domain — and note that these are YOUR pages

Google calls this section **App domain** or **Branding**, and it asks for three
links: an **application home page**, a **privacy policy**, and a **terms of
service**. Its own note explains why: *"To protect you and your users, Google
only allows apps using OAuth to use Authorised Domains."*

**These describe your application, not SkimMail the project.** You registered
this OAuth application, so in Google's eyes you are its developer. The consent
screen your users see carries your links, and the
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy)
— including its Limited Use requirements — applies to **you** as that
developer. Solutions101 has no visibility of your application and cannot act
for it.

What that means in practice:

- **You need a domain you control and can verify.** The pages must live on it,
  the privacy policy must be on the **same domain** as the home page, and you
  verify that domain as a **Domain property** in Google Search Console — a
  DNS-level TXT record, not a "URL prefix" property.
- **A `*.github.io` address will not work.** Verifying a Domain property means
  putting a TXT record at that name, and the DNS zone for `github.io` is not
  yours. Use a domain you own.
- **The authorized domains must cover every URI in the project, including your
  redirect URI** — which for SkimMail is `<BASE_URL>/api/oauth/callback`, on
  *your* server's domain.
- **If you have no public domain at all**, this is another reason to use the
  manual paste flow, whose redirect lands on `http://localhost:8642`.

**Writing the privacy policy.** It has to describe what your instance does with
Google user data, and you may find SkimMail's own privacy statement a useful
starting point — but read it and adapt it rather than copying it. It describes
the software's behaviour truthfully as of the version it was written for, and
it is not a statement anyone else can make on your behalf. Two things it will
not know about your instance: whether you have configured a notification
channel, and whether you have configured an AI provider. Both send data
somewhere, and both must be disclosed in your policy if you use them.

### 4. Create the OAuth client

In APIs & Services ▸ Credentials, create a new OAuth client ID of type
**Web application** — not Desktop app. SkimMail sends a client secret on
every token request (it is a confidential client on both flows), which only
a Web application client is issued.

### 5. Add both redirect URIs

Under this client's **Authorized redirect URIs**, add the URI (or URIs) from
the table in "Before you start" above. Type them exactly, or better, copy
them from Settings ▸ About ▸ Setup health ▸ OAuth once you've saved a
`BASE_URL` — typing a redirect URI by hand is the single most common cause of
`redirect_uri_mismatch`.

### 6. Copy the client ID and secret into SkimMail

Copy the **Client ID** and **Client secret** Google shows you, then paste
both into Settings ▸ About ▸ Setup health ▸ OAuth ▸ Google in SkimMail. They
take effect immediately — no restart needed — unless `GOOGLE_CLIENT_ID` /
`GOOGLE_CLIENT_SECRET` are set in the environment, in which case the
environment always wins and the fields show as locked.

### The seven-day trap

A consent screen left in publishing status **Testing** issues refresh tokens
that Google revokes after **seven days**, for any scope beyond name, email
and profile — which includes the mail scope. The account then stops syncing
and has to be reconnected, every week. Moving the app to **In production**
(step 3 above) is what stops this. The cost is an "unverified app" warning at
consent and a cap of 100 users, both fine for a self-hosted instance.

### The "unverified app" warning is normal

`https://mail.google.com/` is a *restricted* scope, so until your application
passes Google's independent security assessment, the consent screen warns
about it. That is expected, not a misconfiguration, and it must not be
"fixed" by requesting a narrower scope — a narrower scope (like
`gmail.modify`) grants Gmail's REST API only, and `imap.gmail.com` rejects
it outright.

## Microsoft

> **A Microsoft registration made this way was used successfully on
> 2026-09-18** — a personal Outlook account connected, thirteen folders listed,
> mail synced. That is the first time anyone on this project had watched it
> work, and it is the only Microsoft case that has been watched: a Microsoft 365
> **work or school** tenant is a different registration under an administrator
> who can block the app, and no one has tried one. The steps below describe what
> each control *does* rather than promising an exact label or click path —
> console UIs get renamed constantly, and a confidently wrong button name is
> worse than a description. If you connect a Microsoft mailbox, a report of what
> actually happened (and what differed from this page) is genuinely useful.

### 1. Start a new app registration

In the [Azure portal](https://portal.azure.com), go to Microsoft Entra ID ▸
App registrations ▸ New registration, and give it a name.

### 2. Choose supported account types

Azure asks who may sign in. SkimMail always authorizes against Microsoft's
**common-tenant** endpoint (`login.microsoftonline.com/common`), which is
what lets both personal and work/school accounts use the same registration —
so this setting, not a separate SkimMail setting, decides who can actually
sign in:

- **Personal Microsoft accounts only** if you're only connecting an
  Outlook.com, Hotmail or Live.com mailbox.
- **Accounts in any organizational directory and personal Microsoft
  accounts** if you want both personal and work/school mailboxes to be able
  to sign in through this same registration.
- **Accounts in this organizational directory only** if you're only
  connecting mailboxes inside your own tenant.

### 3. Add the Web platform and both redirect URIs

Under this app's **Authentication** settings, add a **Web** platform (not
"Mobile and desktop applications" — that shape is for a public client, which
does not send a secret, and SkimMail sends one on every token request). Add
the URI (or URIs) from the table in "Before you start" above as redirect
URIs on that platform.

### 4. Create a client secret

Under **Certificates & secrets**, create a new client secret and copy its
**value** immediately — Microsoft shows it exactly once.

### 5. Add the delegated API permissions

Under **API permissions**, add the delegated permission SkimMail requests
for mail: **Office 365 Exchange Online ▸ IMAP.AccessAsUser.All**. Do
**not** also add a Microsoft Graph mail permission (like `Mail.Read` or
`Mail.ReadWrite`) alongside it — an access token carries exactly one
audience, and Entra either refuses outright with `AADSTS28000` or, worse,
silently issues a token for whichever resource was named first, which then
fails at the IMAP server with an error that points nowhere. The remaining
scopes SkimMail asks for at sign-in (`offline_access`, `openid`, `email`,
`profile`) are standard OpenID Connect scopes tied to your app's own
identity, not a separate API resource, and do not need a permissions entry
here.

### 6. Copy the application (client) ID, secret, and tenant into SkimMail

From the app's **Overview** page, copy the **Application (client) ID**. Note
which tenant/directory the app was registered in — it does not change who
can sign in (that's decided by step 2), but it is where you come back to if
you ever need to rotate the secret or change permissions. Paste the
application (client) ID and the client secret value into
Settings ▸ About ▸ Setup health ▸ OAuth ▸ Microsoft in SkimMail.

## Why a single Web-application client can carry a `localhost` redirect

This is the detail that makes registering one confidential client, with two
redirect URIs, actually work — rather than needing two separate
applications or client types.

Google's own documentation states redirect URIs must use HTTPS, with one
named exception: *"Localhost URIs (including localhost IP address URIs) are
exempt from this rule."* Microsoft Entra goes further for this one
hostname specifically: it ignores the port component when matching a
`localhost` redirect URI — but **not** for `127.0.0.1`, which Entra treats as
an ordinary IP literal, port and all. That asymmetry is exactly why the
loopback redirect is the literal string `localhost` and not an IP address:
`http://127.0.0.1` cannot even be added through the Azure portal's own UI at
all — it needs a manifest edit — while `http://localhost:8642` is a normal
entry on a normal Web application client on both providers.

## Verify it works

1. In Settings ▸ About ▸ Setup health ▸ OAuth, use the **Test round trip**
   button next to the provider you just configured. It performs a real
   round trip to the provider and back — accepting the redirect URI without
   creating an account — and reports **"Round trip OK — _n_ ms, redirect URI
   accepted, no account was created."** on success, or
   **"_Provider_ rejected the request"** if something is still wrong.
2. Then add one real account: Add account ▸ Google or Outlook ▸ *Continue
   with Google/Microsoft* (or *No public address? Connect by pasting the
   sign-in result instead*, if `BASE_URL` isn't set) — and confirm its
   folders list and a sync completes.

## Troubleshooting

| What you see | Cause | Fix |
|---|---|---|
| `redirect_uri_mismatch` (on the provider's own consent page, before you ever get back to SkimMail) | The redirect URI registered on the application doesn't match, character for character, the one SkimMail sent — a typo, a missing/extra trailing slash, `http` vs `https`, or the wrong port. | Copy both redirect URIs from Settings ▸ About ▸ Setup health ▸ OAuth rather than typing them, and register both exactly as shown. |
| `invalid_client` | The provider doesn't recognise the client id/secret pair — usually a copy-paste mistake, a secret that was regenerated after you copied the old one, or the application itself was deleted/disabled. | Re-copy the client id and (regenerate and) re-copy the secret from the provider console into Settings ▸ About ▸ Setup health ▸ OAuth. |
| `access_denied` | Either you clicked Cancel/Deny on the provider's consent screen, or — for Google Workspace specifically — an admin's API access control policy blocked the app outright (a different, stricter case than the ordinary unverified-app warning; see below). | Try again and approve the consent screen, or ask a Workspace/tenant admin to allow the app. |
| "This app is blocked" (Google Workspace) | A Workspace admin's API access control policy restricts which unverified third-party apps organization members may authorize. This is an admin decision, not a SkimMail or user setting. | Only a Workspace admin can allow it, from the Admin console's API access control settings — or move the Google Cloud project to "In production" and complete verification. |
| `oauth_not_configured` | SkimMail's own error: shown when a sign-in is started before both the client id and client secret are saved for that provider. | Finish saving both fields under Settings ▸ About ▸ Setup health ▸ OAuth before offering the sign-in button. |
| `AADSTS28000` | A Microsoft Graph mail permission (like `Mail.Read`) was added to the app registration alongside `IMAP.AccessAsUser.All` — an access token can carry only one resource's scopes. | Remove the Graph permission from API permissions and keep only `IMAP.AccessAsUser.All`. |
| A Gmail or Outlook account keeps needing reconnecting, roughly every seven days | The seven-day trap: the Google consent screen is still in publishing status **Testing**. | Move it to **In production** (see the Google section above). |
| A sign-in fails and SkimMail explains why in a message at the bottom of the screen | Normal since 1.18.0. Before it, every one of these failures returned you to an unchanged screen — the server named the reason in the address bar and nothing read it. | Read the message. If it ends with a code SkimMail does not recognise, that code came from the provider unchanged and is worth searching for verbatim. |

## See also

- [Accounts](Feature-Accounts) — the full OAuth account reference: scopes,
  both redirect URIs, re-authenticating, and what OAuth does and doesn't do
- [App password or OAuth?](Gmail-or-Outlook-sign-in-choice) — whether you
  need OAuth at all
- [Configuration](Configuration) — `BASE_URL`, `GOOGLE_CLIENT_ID` /
  `GOOGLE_CLIENT_SECRET`, `MICROSOFT_CLIENT_ID` / `MICROSOFT_CLIENT_SECRET`
- [Security](Security) — what SkimMail does and does not protect against
  once a mailbox is connected

---

SkimMail · skimmail@base101.app · 2026-09-18 · commit `f525934`
