# MailDraft: Gmail MCP Server for Claude, ChatGPT, Gemini and AI Agents

**Let your AI assistant write your Gmail drafts, with your CV or other files attached, and you press Send.**

MailDraft is a remote MCP (Model Context Protocol) server for Gmail. AI assistants such as Claude, ChatGPT and Gemini use it to:

- write emails as **Gmail drafts with attachments**;
- thread **follow-ups** under the emails you already sent;
- check **who replied, who sent an auto-reply and which addresses bounced**.

It has no send tool. Every email waits in your Drafts folder until you review it and send it yourself.

**Try it free:** [maildraft-theta.vercel.app/signup](https://maildraft-theta.vercel.app/signup) (free beta) · **Get MailDraft for your team:** [pronauman.com](https://pronauman.com)

![MailDraft dashboard: KPI cards, drafts per day against the previous period, drafts by AI app, reply outcomes, Gmail labels and mailboxes](screenshots/overview.png)

---

## What it does

| | |
|---|---|
| **Drafts with attachments** | Upload CVs, portfolios or rate cards once, or add them from a Google Drive, Google Docs or Dropbox link. Your AI attaches them by name: *"use my Hospitality CV"*, and can replace a file from a link after you update it. |
| **Threaded follow-ups** | Your AI finds the email you sent and writes the follow-up in the same Gmail thread. |
| **Reply and bounce tracking** | Give it the addresses from your tracking sheet and get back *replied*, *auto-reply*, *bounced* or *no reply* for each. Your AI can then update the sheet. |
| **Gmail labels** | Your AI labels drafts as it writes them (*Applied*, *Follow-up*) and labels emails later (*Interview*, *Rejected*), so your Gmail stays organised. |
| **Gmail search** | Full Gmail search syntax: `in:sent to:hr@company.example newer_than:7d`. |
| **Several Gmail accounts** | Connect many mailboxes. On the consent screen you choose which ones each AI app may use. |
| **Never sends** | Drafts only, by design. You stay in control of every email that leaves your account. |
| **Analytics dashboard** | Drafts per day by AI app, week-over-week change, reply rate, bounce rate, Gmail label counts and per-mailbox numbers. |
| **Dashboard** | Mailboxes, attachments, connected apps, daily draft limits and a full activity log. |
| **Free beta accounts** | Sign up with email and password. Each account is private: your mailboxes, files, apps and activity are visible only to you. |

## Who it is for

- **Job seekers:** tailored applications to dozens of employers, each with the right CV, plus follow-ups a week later.
- **Recruiters and agencies:** draft candidate submissions and client outreach from several inboxes.
- **Freelancers and consultants:** proposals with your portfolio attached, and a clear view of who replied.
- **Sales and cold outreach:** personalised first emails and follow-ups that you approve before they go out.

## Example prompts

> Draft an application to careers@northwind.example for the Front Office Associate role and attach my Hospitality CV.

> For every lead in my sheet that I emailed last week and that hasn't replied, draft a short follow-up in the same thread.

> Check replies for the addresses in column C and mark Replied or Bounced in the Status column.

> Label every reply that invites me to an interview as "Interview" in Gmail.

## How MailDraft is different

- **Attachments work.** Many Gmail MCP servers create text-only drafts. At the time of writing, Google's own Gmail MCP `create_draft` tool does not support them either. MailDraft attaches your stored files.
- **No Google Cloud project, no app verification.** MailDraft signs in to Gmail over IMAP with a Google **app password**. You don't need to set up OAuth consent screens or the Gmail API, and you don't wait for Google's restricted-scope security review.
- **Works with the AI app you already use.** Claude, ChatGPT, Gemini and other apps that accept remote MCP servers, on the web, desktop and mobile. It is a hosted server with standard OAuth sign-in, not a script that only runs on one laptop.
- **Safe by default.** There is no send tool, you pick which mailboxes each app may use, daily draft limits apply, and every call is logged.

## How it works

```mermaid
flowchart LR
  C["AI app: Claude, ChatGPT, Gemini, ..."] -- "OAuth 2.1 + PKCE sign-in" --> M[MailDraft server]
  C -- "MCP tools over HTTPS" --> M
  M -- "IMAP with app password:<br/>save drafts, search, read" --> G[(Gmail)]
  O[You] -- "dashboard" --> M
  O -- "review and send" --> G
```

1. Create a free account, add a Gmail mailbox with a Google app password and upload your attachments.
2. In your AI app, add MailDraft's server URL as a custom connector or app, then approve it on the MailDraft consent screen.
3. Ask your AI to write, follow up or check replies. Drafts show up in Gmail, ready for you to send.

## MCP tools

| Tool | What it does |
|---|---|
| `list_mailboxes` | Mailboxes the app may use, with today's draft count, daily limit and stored attachments |
| `create_draft` | Save a Gmail draft with optional attachments and Gmail labels; can thread it as a follow-up |
| `search_mail` | Search the mailbox with Gmail search syntax |
| `read_message` | Read one email's headers and text |
| `check_replies` | Replied / auto-reply / bounced / no reply for a list of addresses |
| `label_message` | Add or remove Gmail labels on an email, e.g. *Interview* |
| `add_attachment_from_link` | Save a file from a Google Drive, Docs or Dropbox link, e.g. an updated CV |
| `list_drafts` | Drafts still waiting for review |
| `delete_draft` | Delete one draft, e.g. to replace it with a corrected version |

Works with AI apps that connect to remote MCP servers:

- **Claude** (web, desktop, mobile) and **Claude Code**
- **ChatGPT** (custom MCP connectors)
- **Gemini** (custom apps in the Gemini app, Gemini CLI)
- **Meta Muse** (through a custom connector)
- **Cursor**, **VS Code / GitHub Copilot**, **Windsurf** and other MCP clients that support Streamable HTTP and OAuth

## Security

- **Drafts only.** The server has no code path that sends email.
- **Your approval for every app.** Each AI app goes through a consent screen where you sign in to your MailDraft account, and only gets the mailboxes you tick.
- **Private accounts.** Passwords are hashed with scrypt, and every account only reaches its own mailboxes and data.
- **Encrypted secrets.** App passwords are stored with AES-256-GCM. OAuth tokens are stored only as hashes, refresh tokens rotate on every use, and authorization codes are single use.
- **Easy to revoke.** Revoke an app in MailDraft, pause a mailbox, or delete the app password in your Google account.

## Screenshots

<table>
  <tr>
    <td><img src="screenshots/mailbox.png" alt="Mailbox with stored CVs and activity log"><br><sub>Mailbox: stored attachments and activity</sub></td>
    <td><img src="screenshots/consent.png" alt="OAuth consent screen with per-mailbox access"><br><sub>Consent: choose which mailboxes an app may use</sub></td>
  </tr>
  <tr>
    <td><img src="screenshots/activity.png" alt="Activity log of AI tool calls"><br><sub>Activity: every tool call and change</sub></td>
    <td><img src="screenshots/add-mailbox.png" alt="Add a Gmail mailbox with an app password"><br><sub>Add a Gmail mailbox with an app password</sub></td>
  </tr>
  <tr>
    <td><img src="screenshots/connections.png" alt="Connected AI apps: Claude, ChatGPT and Gemini CLI with their mailbox access"><br><sub>Connections: Claude, ChatGPT, Gemini and more</sub></td>
    <td><img src="screenshots/connect.png" alt="Connect page with steps for Claude, ChatGPT, Gemini and other MCP apps"><br><sub>Connect: steps for each AI app</sub></td>
  </tr>
  <tr>
    <td><img src="screenshots/account.png" alt="Account page with free beta plan usage, password change and account deletion"><br><sub>Account: plan usage, password, delete account</sub></td>
    <td><img src="screenshots/mobile.png" alt="Mobile layout" width="240"><br><sub>Works on mobile</sub></td>
  </tr>
</table>

## Built with

Next.js 16 · TypeScript · Tailwind CSS · shadcn/ui · Model Context Protocol (Streamable HTTP) · OAuth 2.1 with PKCE and dynamic client registration · IMAP (imapflow) · Postgres · hosted on Vercel

## FAQ

**Does MailDraft send emails?**
No. It only creates drafts. You open Gmail, review each draft and press Send yourself.

**Do I need the Gmail API or a Google Cloud project?**
No. MailDraft uses IMAP with a Google app password. You need 2-Step Verification on the Google account to create one.

**Does it work with Google Workspace accounts?**
Yes, if the Workspace admin allows app passwords.

**Which AI assistants can use it?**
Any AI app that can add a remote MCP server: Claude, ChatGPT, Gemini, Meta Muse (via a custom connector), Cursor, VS Code and others. What your app allows can depend on its plan and region.

**Can it handle more than one Gmail account?**
Yes. Add as many mailboxes as you need and choose which ones each connected app may use.

**What does the free beta include?**
One Gmail mailbox, 10 drafts a day, 2 attachments up to 2 MB each, and 1 connected AI app. Limits may change during the beta.

**Is the source code available?**
The source is private. You can use the hosted free beta, or get a private install for your team. See below.

## Get MailDraft

I set MailDraft up for individuals and teams:

- **Hosted for you:** your own MailDraft instance with your domain, ready to connect to your AI apps.
- **Install for your team:** deployed on your infrastructure, with handover.
- **Custom features:** other email providers, CRM or Google Sheets workflows, team accounts.

**Contact:** [pronauman.com](https://pronauman.com)

---

© 2026 Noman Asif. MailDraft is not affiliated with or endorsed by Google, Anthropic, OpenAI or Meta. Gmail and Gemini are trademarks of Google LLC, Claude of Anthropic, ChatGPT of OpenAI, and Muse of Meta.
