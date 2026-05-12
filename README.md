# Dumpbox

**Personal chaos organizer.** Built for a small marketing team that needed
one place to drop every email, link, screenshot, and meeting note — and
have it sort itself out.

Items dumped into the app are called **dumplings**. The morning briefing
email is called **Dim Sum**.

This is a personal/private project. The source lives in a private repo.
If you want to fork it or run your own instance, see [Forking](#forking)
at the bottom of this README.

## Screenshots

<!-- Add real screenshots to /screenshots and update the paths below. -->

![Dashboard](screenshots/dashboard.png)
*Dashboard — Inbox, priorities, stat cards, entity cards.*

![Dim Sum briefing](screenshots/briefing.png)
*The daily Dim Sum briefing email.*

![Ask the Chef](screenshots/chat.png)
*Ask the Chef — chat across the wiki, tasks, and decisions.*

## What it does

- Forward any email to a dedicated address and the app extracts tasks,
  decisions, pending responses, and the people/companies involved.
- Auto-builds a wiki page per person, company, and project from the stream
  of dumplings.
- Daily AI briefing email ("Dim Sum") summarising what needs attention,
  what's overdue, and what's been waiting on someone too long.
- Weekly strategic digest written by a stronger model.
- Chat interface ("Ask the Chef") for asking questions across the wiki,
  tasks, and decisions.
- A "Resource Library" of links and receipts, auto-extracted from inbound
  email, with project association and pin-to-dashboard.
- KPI dashboard, franchise audits, review tracking — domain-specific
  features for a marketing-ops use case.

## Stack

- **Framework**: Next.js 14 (App Router), TypeScript
- **Database**: Supabase (Postgres + RLS + `pg_trgm`)
- **AI**: Anthropic Claude
  - Sonnet for ingest, briefings, nudges, chat
  - Haiku for wiki synthesis and email drafting
  - Opus for the weekly strategic digest
  - Anthropic Managed Agents for the chat interface
- **Email**: Postmark (inbound + outbound)
- **Hosting**: Vercel
- **Auth**: Google OAuth via Supabase Auth, gated by an `ALLOWED_EMAILS`
  env var (the app is single-tenant — there is no signup flow)

## Architecture sketch

```
inbound email ──┐
paste / chat ───┤
meeting note ───┴──▶ ingest pipeline ──▶ tasks + decisions + entities
                                       └─▶ wiki queue ──▶ wiki pages
                                       └─▶ saved links / receipts

dashboard ◀── tasks / wiki / entities
chat (Managed Agent) ◀── tools: update_task, create_task, ...
cron ──▶ Dim Sum briefing, nudges, weekly digest, wiki processor
```

### Ingest pipeline

Accepts email (Postmark webhook), pasted text, chat, or meeting notes.
Dedupes by message ID, uploads attachments to Supabase Storage, is
sender-aware (looks up the `From` address in entity aliases so "I/me/my"
resolves to the right person), feeds existing open tasks into the model
prompt to prevent duplicate task creation, and resolves entities via
fuzzy matching + aliases.

### Wiki

Wiki pages are decoupled from ingest — updates queue in a `wiki_queue`
table and a separate processor route works through them. Human-written
"pinned sections" are preserved across Claude rewrites.

### Email prefix commands

The email subject (or first few lines of the body) can include:

- `FYI:` — context only, no tasks created
- `TRACK:` — create a task but mark the user as monitoring, not doing
- `RECEIPT:` — receipt-specific path (extract metadata, save to library)
- `NOTE:` — attach a user note as context for the model
- `PROJECT:` — tag the ingest with a project, auto-create if new

## Status

Built and maintained by one person for a small in-house team. Not
accepting issues, PRs, or feature requests — it's tailored very
specifically to that team's workflow. Sharing the docs publicly because
people have asked what it is.

## Forking

If you want to run your own instance:

1. **Reach out** — contact me (below) and I'll add you as a collaborator
   on the private repo or send a clean snapshot.
2. **You'll need**: a Supabase project, a Vercel account, a Postmark
   account, an Anthropic API key, and an Anthropic Managed Agent set up
   with the chat tools listed above.
3. **First-run setup** is documented in `CLAUDE.md` inside the private
   repo — covers the Supabase migrations, OAuth provider config, the
   `ALLOWED_EMAILS` env var that gates sign-in, cron secret, single-org
   assumption, and Postmark inbound configuration.

---

Built by **[Brandy Murch](https://github.com/brandymurch)** ([@brandymurch](https://github.com/brandymurch)).
Contact: brandy.murch@gmail.com.
