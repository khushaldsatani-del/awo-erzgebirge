# Chat directory

All chats are Claude Code cloud sessions on the `awo-erzgebirge` environment, tagged `awo-erzgebirge`.
To message another chat directly, use `send_message` with its session ID. For anything that must
last, write a handoff file instead (see `docs/handoffs/README.md`) — messages are not stored in the repo.

| Chat | Session ID | Branch prefix | Owns |
|---|---|---|---|
| Coordinator (research & monitoring) | `session_015uqw97NvnZ6nQanPjWGRtp` | `coordinator/` | `docs/` |
| Design (Framer) | `session_015uqw97ATwEFi7MYywBbxre` | `design/` | `framer/` |
| Frontend (user side + shared UI) | `session_015uqw95AQfSwbhBc6t2c2qZ` | `frontend/` | `frontend/`, `shared/` |
| Backend (shared API) | `session_015uqw97K5c4PMmY9HxoNCB4` | `backend/` | `backend/` |
| Admin panel | `session_015uqw97ecrJNXa8KYd5uhko` | `admin/` | `admin/`, `shared/` |
| Git (commits, merges, errors) | `session_015uqw96KxAZXoqgoUxNAiya` | — (merges to `main`) | repo hygiene |
| Accessibility plugin | not created yet | `a11y/` | `accessibility-plugin/` |
