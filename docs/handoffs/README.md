# Handoffs between chats

One file per handoff: `YYYY-MM-DD-<from>-to-<to>-<topic>.md`, e.g.
`2026-12-03-design-to-frontend-homepage.md`. Commit and push it on your branch, then tell the user
(or the Coordinator chat) so the receiving chat can pull it.

## Template

```markdown
# <Topic>

**From:** <chat>  **To:** <chat>  **Date:** YYYY-MM-DD
**Branch / commit:** <where the related work lives>

## What I need / what I'm handing over
<one paragraph>

## Details
<specs, field lists, links to Framer frames, API shapes, file paths>

## Open questions
- <anything the receiver must decide or ask the user>

## Done when
<how the receiver knows the handoff is complete>
```

When the receiver has acted on it, they add a line at the bottom: `**Picked up:** <date>, <branch>`.
