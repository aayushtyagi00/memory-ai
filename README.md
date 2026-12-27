<div align="center">

# 🧠 Memory AI

**A personal library for originals, searchable document text, notes, source-grounded Q&A, and reminders — powered by Supabase and Google Gemini.**

[![Live Demo](https://img.shields.io/badge/Live%20App-memory--ai--two--eta.vercel.app-6D28D9?style=for-the-badge&logo=vercel&logoColor=white)](https://memory-ai-two-eta.vercel.app)
[![React](https://img.shields.io/badge/React-18.3-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-8.3-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Supabase](https://img.shields.io/badge/Supabase-Auth_%26_RLS-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![Playwright](https://img.shields.io/badge/E2E-Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)](https://playwright.dev/)

[Open Live App](https://memory-ai-two-eta.vercel.app) • [Features & Limits](#-features-and-limits) • [Tech Stack](#-tech-stack) • [Local Setup](#-local-setup) • [Checks](#-checks)

</div>

---

## ✨ Overview

**Memory AI** keeps original documents, extracted searchable text, personal notes, grounded AI Q&A, and timezone-aware reminders in one owner-scoped vault. Every answer must trace back to matched excerpts stored in your library so you can always verify the original evidence.

```mermaid
flowchart LR
    U[User Browser] -->|Local Parse: PDF / DOCX / XLSX| P[In-Browser Extraction]
    U -->|Verified Session| S[Supabase Auth + RLS + Storage]
    U -->|BYO Gemini Key| G[Google Gemini API]
    S --> C[Searchable Chunks & Reminders]
    C -->|Bounded Excerpts + Quote Check| G
```

## 💻 Local setup

Use Node 24, then run `npm ci` and `npm run dev`.

Login is required. Legacy demo session flags cannot grant access. Restored sessions are verified with Supabase before protected pages open.

For cloud sign-in, set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` using `.env.example`, then follow [deployment instructions](docs/DEPLOYMENT.md). The migrations and Edge Functions must also be deployed.

## 📋 Features and limits

- PDF, DOCX, XLSX, TXT, Markdown, CSV, JSON, PNG, JPG and WEBP uploads, up to 15 MB. Originals are retained. Convert unsupported legacy `.doc` files first.
- Text PDFs, Word documents and spreadsheets are parsed locally. Scanned PDFs/images require AI transcription. Failed extraction is visible, with the saved original available for review or retry.
- Cloud Q&A searches user-owned text chunks and sends bounded excerpts to Google Gemini. Source quotes must match stored text. AI synthesis and OCR can still be wrong; review original evidence.
- Both demo and cloud accounts use each user's own Gemini key, tested in Settings and saved to their authenticated Supabase account. Row-level policies restrict access to the owner; signing out clears the browser copy and signing in restores the saved key. Privileged database administrators can access stored keys. AI requests go directly to Google under that key's project/quota; no shared server key is used for AI. Without a key, grounded text excerpt search remains available.
- Timezone-aware reminders, completion, duplicate checks, and optional email delivery after configuring Resend and a scheduler. The local demo sends no emails.
- Plaintext backup export/restore up to 50 MB. Restore adds records. Sample documents without binary originals restore as notes. Large-vault archival export is not implemented; download originals individually.
- Retryable purge removes memories, originals, linked reminders and chats. Cleanup failures are reported. Cloud account deletion requires successful purge first.
- Public app assets are precached for offline warm starts. Cloud writes and AI require a connection. There is no hidden offline queue or automatic demo/cloud synchronization.

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18.3, TypeScript 5.7, React Router 7, Tailwind CSS 3.4, Lucide React |
| **Local Document Parsing** | `pdfjs-dist` (PDF), `mammoth` (DOCX), `read-excel-file` (XLSX), `fflate` |
| **Backend & AI** | Supabase (Auth, Postgres + RLS, Storage, Edge Functions), Google Gemini API (BYO key) |
| **Build & Testing** | Vite 8.3, Vitest 5, PGlite, `fake-indexeddb`, Playwright, Deno Edge checks |

## 📁 Key Directories

- `src/` — Application UI, local parsing, sync, and grounded search
- `supabase/` — Database migrations, RLS policies, and Edge Functions
- `docs/DEPLOYMENT.md` — Cloud setup, migrations, Edge Functions & reminder scheduler
- `e2e/` — Playwright end-to-end tests
- `audit/` — Baseline audit and remediation notes
- `screens/` — Standalone design references (not the shipped app)

## ✅ Checks

```sh
npm run typecheck
npm test
npm run check:edge
npm run build
npx playwright install chromium
npm run test:e2e
```

Tests cover source validation, persistent originals, storage failures/concurrency, backup round-trips, quotas, tenant boundaries, chat ownership, reminder leasing, and browser workflows. `screens/` contains standalone design references, not the shipped application.

See [the baseline audit](audit/PROJECT_AUDIT.md) and [current remediation notes](audit/REMEDIATION.md).

---

<div align="center">
  <sub>Built by <a href="https://github.com/aayushtyagi00">Aayush Tyagi</a> · <a href="https://memory-ai-two-eta.vercel.app">memory-ai-two-eta.vercel.app</a></sub>
</div>
