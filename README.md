# RelayForge — Exposure improvement run

RelayForge is a four-seat autonomous software factory using BAND and OpenCode. This run is built in a fresh BAND room and a fresh result repository, with no earlier implementation used as its starting point.

## Repository contents

- `FACTORY.md` — reusable architecture, roles, costs and failure handling.
- `mandates/` — generic reusable instructions for each configured seat.
- `factory/agent.py` — common persistent-identity launcher.
- `factory/task-dispatch.md` — the only human task dispatch for this run.
- `room.json` — complete room evidence, added after the run.
- `usage.json` — actual model usage, generated from the OpenCode session database.
- `stage-1/` through `stage-4/` — each completed stage's own source, Dockerfile and RUN.md.
- `.github/workflows/verify.yml` — official offline and clean isolated verification.

The current factory uses four independent model roles: `iceman-free` for coordination, `deepseek-v4.1-flash-free` for systems, `mimo-v2.6-flash-free` for product integration, and `big-pickle` for independent quality review.

No credentials or private configuration are committed. Final claims, actual checks and residual risks are recorded only after the corresponding evidence exists.
