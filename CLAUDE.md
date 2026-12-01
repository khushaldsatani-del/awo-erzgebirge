# AWO Erzgebirge — website redesign

Redesign of https://awo-erzgebirge.de/ (social welfare organisation, German-language site).
Two panels on one shared backend:

- **User side** (public website): visitors read news, job postings, documents (PDFs), fill in forms.
- **Admin side**: staff publish and manage job posts, news posts, PDFs, forms and other content.
- **Accessibility plugin**: a separate widget for people with disabilities, embedded in the user side.

**Phase 1 is design (Framer). No production code until the designs are approved.**

## Repository layout

| Folder | Owner chat | Contents |
|---|---|---|
| `framer/` | Design | Page and component specs, Framer links, exported assets |
| `frontend/` | Frontend | Public user-side website |
| `admin/` | Admin | Admin panel (content management UI) |
| `backend/` | Backend | API, database, auth, file storage — serves both frontend and admin |
| `shared/` | Frontend + Admin | Design tokens, UI components and types used by both panels |
| `accessibility-plugin/` | Accessibility | The accessibility widget; `reference/` holds the reference video/notes |
| `docs/` | Coordinator | Brief, decisions, status, research, handoffs between chats |

A chat only edits its own folder. To change another chat's folder, write a handoff (below).

## The chats

| Chat | Role |
|---|---|
| **Coordinator** | Research, planning, monitoring the other chats, keeps `docs/status.md` and `docs/decisions.md` |
| **Design** | Framer designs for every page of both panels; writes specs into `framer/` |
| **Frontend** | User-side site + shared UI used by admin |
| **Admin** | Admin panel screens and workflows |
| **Backend** | Data model, API and auth shared by frontend and admin |
| **Git** | Commits, branches, merging, pull requests, resolving git errors |

## Passing information between chats

Every chat runs in its own container, so **the repository is the shared memory**. Anything another
chat needs must be committed and pushed — nothing on one chat's disk is visible to another.

1. **Handoffs** — `docs/handoffs/YYYY-MM-DD-<from>-to-<to>-<topic>.md` using the template in
   `docs/handoffs/README.md`. Commit it, push it, then tell the user (or the Coordinator) it exists.
2. **Decisions** — anything that affects more than one chat (stack, data model, colours, routes)
   is appended to `docs/decisions.md`. Read it before starting work; never contradict it silently.
3. **Status** — the Coordinator keeps `docs/status.md` current. Other chats update their own row
   when they finish or get blocked.

## Git workflow

- `main` is protected by convention: only the Git chat merges into it.
- Every other chat works on a branch named `<chat>/<short-topic>`, e.g. `design/homepage`,
  `backend/job-posts-model`, and pushes it. Pull `main` before starting a new topic.
- Commit messages: `<area>: <what changed>` e.g. `framer: add job listing page spec`.
- Never commit secrets, `.env` files or real personal data from the existing site.

## Conventions

- Site content and UI copy are **German**; code, comments and docs are English.
- Accessibility target: **WCAG 2.2 AA** and the German BITV 2.0 / BFSG requirements, for both panels.
- Stack is not decided yet — see `docs/decisions.md`. Don't scaffold code before it is decided.
