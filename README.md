# WhatsApp-CRM (Wachatra)

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%2B%20Auth-3ECF8E?logo=supabase&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-v4-06B6D4?logo=tailwindcss&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-violet.svg)
![CI](https://github.com/maajankiweb/WhatsApp-CRM/actions/workflows/ci.yml/badge.svg)

## About

WhatsApp-CRM — branded **Wachatra** in the code — is a self-hostable CRM
template for WhatsApp. It is a full Next.js application, not a demo:
shared team inbox, contacts, sales pipelines, template broadcasts,
no-code automations and flows, an AI reply assistant, a public REST API
and an MCP server, all backed by your own Supabase project.

It uses the **official WhatsApp Business Platform (Meta Cloud API)** —
the code calls `graph.facebook.com` for sending messages, template sync
and embedded signup — so you need your own Meta app and WhatsApp
Business number. It is not an unofficial/QR-scraping client.

Fork it, brand it, host it: your code, your database, your domain.

## Highlights

- Official Meta Cloud API integration: webhooks, template sync, media,
  reactions, broadcasts with delivery/read tracking
- Multi-agent shared inbox with assignment, notes, quick replies and
  presence, scoped per account with role-based access
- No-code automations and visual flows (React Flow) with run logs
- Bring-your-own-key AI assistant (OpenAI or Anthropic) with a
  knowledge base and optional auto-reply with human handoff
- Public REST API (`/api/v1`) with scoped API keys, plus an MCP server
  in `mcp-server/` for AI assistants
- India-focused extras in code: Razorpay billing/payments, clinic
  appointments module, business enquiries, reseller accounts
- 50 Supabase SQL migrations, Row Level Security, encrypted tokens
  (AES-256-GCM), Vitest test suite and GitHub Actions CI

## Features

- **Inbox** — conversations on one WhatsApp number, assignment, status,
  notes, quick replies, chat media, voice notes (Opus recorder)
- **Contacts** — tags, custom fields, CSV import, phone deduplication
- **Pipelines** — Kanban sales pipelines with deals linked to chats
- **Broadcasts** — Meta-approved templates, per-recipient variables,
  delivery/read status
- **Automations & flows** — triggers on messages, keywords, new
  contacts or schedule; conditions, waits, tags, webhooks; flow
  templates and run history
- **AI replies** — drafted replies and optional auto-reply, knowledge
  base with full-text or pgvector semantic retrieval, usage tracking
- **Team accounts** — invitations, owner/admin/agent/viewer roles,
  ownership transfer, API keys, notifications
- **Integrations** — Shopify and WooCommerce webhooks, Razorpay
  subscriptions and payment requests, website chat widget
  (`public/js/widget.js`)
- **Vertical modules** — clinic/doctors/appointments and business
  profile/enquiries, reseller client management
- **Landing pages** — marketing, pricing, features and policy pages
  under `src/app/(landing)`, with `next-intl` i18n scaffolding

## Tech Stack

| Layer | Technology |
|---|---|
| App | Next.js 16 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS v4, shadcn/Base UI, Lucide icons |
| Data & auth | Supabase (Postgres, Auth, Storage, RLS) |
| WhatsApp | Meta Cloud API (official WhatsApp Business API) |
| Payments | Razorpay |
| Charts / flows | Recharts, React Flow (`@xyflow/react`), dnd-kit |
| Testing | Vitest; ESLint + Prettier; GitHub Actions CI |
| Extras | MCP server (TypeScript, in `mcp-server/`) |

## Project Structure

```text
WhatsApp-CRM/
├── src/app/
│   ├── (auth)/        # Login, signup, forgot password
│   ├── (dashboard)/   # Inbox, contacts, pipelines, broadcasts,
│   │                  # automations, flows, clinic, business, settings
│   ├── (landing)/     # Marketing and policy pages
│   └── api/           # WhatsApp, AI, billing, integrations, v1 API…
├── src/components/    # UI components
├── src/lib/           # WhatsApp client, crypto, rate limiting, AI…
├── supabase/migrations/  # 50 SQL migrations
├── mcp-server/        # Model Context Protocol server
├── docs/              # Architecture, public API, MCP, roadmap
└── .env.local.example
```

## Getting Started

Prerequisites: Node.js 20+, a Supabase project, and a Meta app with
WhatsApp Business API access.

```bash
git clone https://github.com/maajankiweb/WhatsApp-CRM.git
cd WhatsApp-CRM
npm install
cp .env.local.example .env.local   # fill in Supabase + Meta values
npm run dev
```

Apply the SQL files in `supabase/migrations/` to your Supabase project
(in order), then open <http://localhost:3000>.

### Environment variables

From `.env.local.example` (names only — never commit real values):

```bash
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
ENCRYPTION_KEY=
META_APP_SECRET=
NEXT_PUBLIC_SITE_URL=
NEXT_PUBLIC_APP_LOCALE=
```

The MCP server has its own `mcp-server/.env.example`
(`WACRM_BASE_URL`, `WACRM_API_KEY`).

Useful scripts: `npm run build`, `npm start`, `npm run lint`,
`npm run typecheck`, `npm test`.

## Deployment

The repository documents deployment on Hostinger Managed Node.js
(fork → connect in hPanel → set env vars → push to `main`), and it runs
anywhere Node.js 20+ does. HTTPS is required for the WhatsApp webhook.
No live demo URL is claimed here; self-hosting is the intended path.

## Contributing

This is a template: the expected flow is fork → customise → deploy.
Bug reports and security issues are welcome upstream; feature work
usually belongs in your fork. See `CONTRIBUTING.md` and
`.github/SECURITY.md`.

## Disclaimer

WhatsApp is a trademark of Meta Platforms, Inc. This project is not
affiliated with or endorsed by Meta. You are responsible for your own
Meta app, WhatsApp Business account, message-template approvals,
messaging costs and compliance with WhatsApp's commerce and messaging
policies. Provided under the MIT License, without warranty.

## Author

Built by **MaaJanki Web Tech** — [maajankiwebtech.com](https://maajankiwebtech.com)
· GitHub: [@maajankiweb](https://github.com/maajankiweb)
