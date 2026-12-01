# Project memory

## Product intent & audience

- Pilgrimage operations management platform (Hajj/Umrah travel coordination).
- Primary users: platform owner, admins, operations staff, and viewers with role-based access.
- Manages the full pilgrim journey: passport/visa, Makkah & Madinah hotel bookings, transport, arrival/departure tracking, and flight manifests.
- Sub-agents (partner travel agencies) are onboarded and tracked within the system.
- Supports spreadsheet import workflows with review queues for rows needing human decisions.

## Brand personality & voice

- Professional, operational, trustworthy — suited to sensitive travel logistics involving government-grade documents.
- Clarity and accuracy prioritized; tone is administrative rather than marketing-facing.

## Visual design & UX direction

- No design has been requested or produced yet; only database verification occurred this turn.
- `.bolt/prompt` specifies global design and UI-stack constraints (JSX + Tailwind, Lucide icons, `@/` alias) — see that file for authoritative instructions.

## Decisions, constraints & rationale

- Backend: Supabase (Postgres) with migrations already applied; database is live and connected to the app.
- Row-level security is enabled on every table; a backup table is intentionally locked to all reads (informational, safe state).
- Schema covers: staff profiles (with password-change tracking & deactivation history), sub-agents, pilgrims (passport, visa, hotels, transport, planned vs. actual dates, confirmation tracking), import batches (created/duplicate-skip counts, review queue), audit trail (who/when/what changed), flight itineraries (group manifests, passenger counts, document generation tracking), proposed-agents approval table.
- Reference data pre-seeded: 10 hotels (Makkah/Madinah), 6 transport routes, 30 vehicle price rates.
- Transactional/operational tables (staff, pilgrims) are intentionally empty until populated through app usage.

## Open questions & assumptions

- Assumed the pilgrimage type is Hajj/Umrah based on Makkah/Madinah references; exact scope (both or one) unconfirmed.
- No frontend UI has been built yet; database-first workflow suggests UI screens will follow the schema shape.
- Unconfirmed whether the proposed-agents approval workflow is actively used or placeholder.
- No indication yet of reporting/analytics requirements beyond the audit trail.