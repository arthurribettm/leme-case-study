# Leme (working name): Multi-Tenant Clinic Management Case Study

Leme is a web platform for small physiotherapy, pilates, and aesthetics clinics that I design, build and test on my own at COREX Studios. It is in use by its first paying customers. The source code is private because the product holds patient health records. A public UI preview with fictional data, no login, and no backend is live at [leme-areas.corex-clinicas.pages.dev](https://leme-areas.corex-clinicas.pages.dev).

## Screens

These come from the public preview. Clinics and patients are fictional, and the interface is in Portuguese.

![Physiotherapy patient record on a computer, with a body map and progress by exercise](docs/img/fisio-record-desktop.png)

![Physiotherapy home screen on a computer](docs/img/fisio-home-desktop.png)

| Physiotherapy home | Aesthetics schedule | Aesthetics client record |
|---|---|---|
| ![Physiotherapy home on a phone](docs/img/fisio-home-mobile.png) | ![Aesthetics schedule on a phone](docs/img/estetica-schedule-mobile.png) | ![Aesthetics client record with package balances on a phone](docs/img/estetica-record-mobile.png) |

## How I test it

- **SQL isolation and integrity suites:** Transaction-rolled-back tests run on PGlite and Supabase to verify cross-tenant isolation, audit trails, `DELETE` rejection, optimistic locking, token hashing, signup caps, and invites. I mutation-tested the isolation suite by breaking RLS rules.
- **API-level role probes:** Scripts log in as owner, clinician, and reception test accounts to verify zero cross-clinic rows across 37 tables and zero financial rows for non-finance roles.
- **Playwright end-to-end suites:** Tests at 360 px, 390 px, and 1280 px cover login, offline queueing and resync, photo uploads, PDFs, imports, ZIP exports, and template-text checks.
- **Data-module unit tests:** Mocked Supabase tests cover pagination past 1,000 rows, preserved queues on 401 expiry, `localStorage` limits, and version conflicts.

## The problem

Small clinics (one to five people) usually run on paper notebooks, scattered WhatsApp chats, and spreadsheets. Owners manage schedules and clinical notes on a phone between appointments. Existing tools often target larger clinics with opaque sales-led pricing, charge per automated message, or make exporting full records difficult.

These clinics need a mobile-first daily workflow shaped around their specialty, fast session notes, WhatsApp appointment confirmations without per-message fees, role separation between clinicians and reception, and full ownership of their records.

## What I built

### Shipped

- **Scheduling and attendance:** Recurring slots, rescheduling, no-show tracking, single-screen daily attendance, and room-conflict checks in aesthetics.
- **Patient records and progress notes:** Interactive body map, tap-driven session notes with repeat-last-session and optional range/strength/gait tags in physiotherapy; multi-procedure visits, session packages with calculated balances, PDF quotes, private before-and-after photos, signed consent, versioned image-release forms, and return reminders in aesthetics.
- **Payments and role isolation:** Branded PDF receipts, monthly PDF summary reports, and database-enforced permissions hiding fees from non-financial staff.
- **Pilates classes:** Group rosters with slot capacity, per-class attendance, and make-up credits when a student cancels ahead of time.
- **WhatsApp reminders with one-tap confirmation:** A `wa.me` reminder queue with a public confirmation link. Patients confirm or cancel in one tap without logging in, and cancellations appear in the clinic's action list.
- **Import, export, and onboarding:** Tolerant CSV and Excel import (normalizing messy dates, phones, and casing while flagging duplicates); owner-only ZIP export (clean CSVs, photos, and guide); one-command onboarding CLI (`nova-clinica`) creating the tenant, owner login, branding, and single-use invite link; plus in-app staff invites and password-reset links.

### Planned

- **Self-service signup with 7-day trial:** Schema, daily cap, and day-8 read-only lock trigger are built, kept behind a closed config flag until CAPTCHA, IP rate limits, and reviewed terms are in place.
- **Automated WhatsApp delivery:** Scheduled messaging via official Meta Cloud API coexistence.
- **Encrypted off-site backups:** Daily encrypted dumps to Cloudflare R2 alongside managed database backups.
- **Frontend migration and clinical extras:** Moving live clinics onto the unified React + Vite + TypeScript frontend, plus exercise sheets, patient self-registration links, and safe offline cold start.

## Architecture

The first version launched on lightweight static PWAs wired to a shared Supabase sync and offline write-queue module so approved screens could go live quickly. In parallel, I built the unified multi-area shell in React, Vite, and TypeScript (shown in the preview) against the same Postgres schema and JSONB contract so clinics can move over screen by screen.

The backend is one Supabase project in São Paulo providing Postgres with Row-Level Security per clinic (`empresa_id`), Supabase Auth, private Storage buckets with signed URLs, and PL/pgSQL triggers for audit trails, optimistic locking (`versao`), and delete protection. Cloudflare Pages serves static assets with strict CSP, `X-Frame-Options: DENY`, and `Referrer-Policy: no-referrer`.

```mermaid
flowchart LR
  Clinic["Clinic Browser or PWA (Static PWA / React + Vite + TS)"] --> Pages["Cloudflare Pages (Static Assets + CSP)"]
  Clinic --> Queue["Local Write Queue (localStorage)"]
  Queue --> Auth["Supabase Auth and PostgREST (RLS by empresa_id)"]
  Auth --> DB["Postgres (Typed Columns + JSONB + Triggers)"]
  Auth --> Storage["Private Storage Bucket (Signed URLs)"]
  Patient["Patient Phone (No Login)"] --> Confirm["Confirmation Page (confirmar.html)"]
  Confirm --> DB
  CLI["Operator CLI (nova-clinica)"] --> DB
```

## Decisions and trade-offs

1. **One shared Postgres backend with RLS per clinic:** Avoids duplicating infrastructure and keeps migrations uniform. Composite `(empresa_id, id)` keys prevent cross-tenant references. The trade-off is blast radius if an RLS policy regresses, mitigated by mandatory SQL isolation tests before every migration.
2. **Typed filter columns plus JSONB, with split financial tables:** Indexed columns sit beside a `dados` JSONB payload so specialties share one core schema. When an API probe showed reception could read monthly fees inside `pacientes.dados` in physiotherapy, I moved fees into a dedicated financial-only table (`pacientes_valores`, matching `sessoes_valores` in aesthetics) enforced by RLS.
3. **One-tap confirmation links before Meta API automation:** Waiting on Meta Tech Provider approval would have delayed the launch, and unofficial WhatsApp automation risks bans. Manual reminders carry a public confirmation link backed by a single-use code: only its hash is stored, tokens expire after the appointment window, and patients never need an account.
4. **Closed self-signup until abuse controls are ready:** Although the trial schema and day-8 read-only lock exist, a config flag keeps signup closed until CAPTCHA, IP limits, and reviewed terms are active.
5. **LGPD-minded records and non-destructive lifecycle:** Triggers reject `DELETE` on clinical tables even for privileged roles, forcing archival via `excluido_em`. Every write logs before/after snapshots to a permission-scoped audit table, and owners can export all CSVs and photos in one ZIP.
6. **Offline write queue without unencrypted cold-start health cache:** Edits on weak Wi-Fi queue locally with backoff and version checks (`PT409`). I avoided caching full health records for offline cold start until I choose between client encryption or schedule-only caching.

## Results so far

Leme is in use by its first paying customers. On test clinics, onboarding to the first recorded appointment takes 4 to 6 minutes. On throttled 4G (1.6 Mbps, 150 ms latency, 4x CPU slowdown), login loads in 3.6 to 4.1 seconds (~240 KB) with zero console errors. API probes confirmed zero leakage across 37 tables.

## What I would do differently and next

I would configure a private remote repository, managed daily backups, and off-site R2 backups from week one, and isolate fee fields into separate tables from the start.

Next, I will migrate live clinics to the unified React + Vite + TypeScript frontend, let owners revoke staff access in-app, enable self-service signup with CAPTCHA and reviewed terms, ship official WhatsApp coexistence automation, and add a privacy-safe offline schedule cache.

## License

The text, diagrams, and screenshots in this repository are licensed under [CC BY 4.0](LICENSE).
