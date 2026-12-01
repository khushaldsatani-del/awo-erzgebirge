# Decisions log

Append-only. Each entry: date, decision, why, which chats it affects. To change a decision,
add a new entry that supersedes the old one — don't edit history.

---

## 2026-12-01 — Design before code
**Decision:** Phase 1 is design in Framer. Frontend, Admin and Backend chats only plan and research
until the Design chat's page specs are approved by the user.
**Affects:** all chats.

## 2026-12-01 — One backend for both panels
**Decision:** The user side and admin side share one backend (API, database, file storage).
Frontend and Admin share UI building blocks through `shared/`.
**Affects:** Frontend, Admin, Backend.

## 2026-12-01 — Accessibility is a requirement, not a feature
**Decision:** Both panels target WCAG 2.2 AA (BITV 2.0 / BFSG). The accessibility plugin is extra
help on top of an already accessible site, not a substitute for it.
**Affects:** all chats.

---

## Open questions (to decide)

- [ ] Tech stack for frontend, admin and backend (e.g. Next.js + headless CMS, or custom API).
- [ ] Does Framer host the final public site, or is Framer only the design tool and we build in code?
- [ ] Which content types the admin manages — confirm from the research inventory (news, jobs, PDFs, forms, locations, events…).
- [ ] Forms: which forms exist, where do submissions go (email, admin inbox, both)?
- [ ] Accessibility plugin features — from the reference video.
- [ ] Hosting, domain and migration of existing content.
