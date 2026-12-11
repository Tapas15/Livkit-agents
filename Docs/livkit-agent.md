# HelmUI + LiveKit Agent Integration (Experiment Plan)

> Status: planning only. No HelmUI code changed for this note.  
> Date: 2026-12-11  
> Scope: how to operate HelmUI through a LiveKit agent/voice operator while preserving HelmUI's existing browser/desktop control and approval model.

## 1. Context

HelmUI is a cross-device workspace UI (React/Vite web, Tauri desktop, Capacitor mobile) with an Express + Drizzle/Postgres API.

Relevant runtime pieces:

| Piece | Role | Key files |
|---|---|---|
| Web chat UI | Chat workspace, `Browser | Desktop` compute mode switch, session cards, takeover UI, agent tool calls. | `apps/web/src/Chat.tsx`, `apps/web/src/store.tsx`, `apps/web/src/agent.ts`, `apps/web/src/api.ts` |
| API control plane | Auth, chat runs, tool execution, SSE events, approvals/audit, session persistence. | `apps/api/src/app.ts`, `apps/api/src/routes/chat.ts`, `apps/api/src/routes/chat-v1.ts`, `apps/api/src/routes/actions.ts` |
| Browser runtime | Playwright worker for isolated web sessions (`brs_*`). Helm API proxies worker and stores events. | `apps/api/src/routes/browser-sessions.ts`, `apps/api/src/lib/browser-worker.ts`, `apps/browser-worker/*` |
| Desktop runtime | KDE/Selkies desktop + control API for real desktop/BrowserOS Neo workflows (`dks_*`). | `apps/api/src/routes/computer-sessions.ts`, `apps/api/src/lib/kde-control.ts`, `kde-computer/debian/control-api.py`, `docker-compose.yml` |
| Existing plan | Target contract for same-chat Browser/Desktop sessions, human-in-loop, no silent mode switch, no exposed secrets. | `Target.md` |

Docker shape (`docker-compose.yml`): `web (5173)` -> `api (8787)` -> `postgres`; plus `browser-worker (8790)`; optional `desktop` profile (`3000/3001` Selkies, `8080` control API).

## 2. Walkthrough (current behavior)

1. User chats in HelmUI web and selects compute mode (`Browser` or `Desktop`).
2. Web can use `/api/chat` (simple OpenAI-compatible proxy) or the richer `/v1/chat/runs` path.
3. `/v1/chat/runs` runs the agent loop server-side: it can emit SSE run events, UI cards, tool results, and approval actions; it persists chat/run data in Postgres.
4. For Browser mode, Helm creates a Playwright worker session and proxies navigate/read/screenshot/input/control through the API. Session/events are stored as `browser_sessions` / `browser_session_events`.
5. For Desktop mode, Helm creates a KDE desktop session and proxies actions to the KDE control API (desktop observe/screenshot/click/type/key/bash/agent-desktop etc.). This is the path intended for BrowserOS Neo / real desktop work.
6. Human-in-loop: control can move to human (`take_control`) and back to agent (`return_to_agent`). Agent automation must pause while human controls.
7. Safety: API auth required; `WORKER_TOKEN` and `KDE_CONTROL_TOKEN` stay server-side env vars; risky external side effects go through approval/audit paths.

## 3. Integration goal

Add a LiveKit-based operator that can understand a user (voice/text) and operate HelmUI's existing browser/desktop sessions safely.

The LiveKit agent should **orchestrate** HelmUI, not replace HelmUI's runtime. HelmUI remains the system of record for sessions, events, approvals, and audit.

## 4. Recommended architecture

**Pattern: external LiveKit Operator sidecar.**

```text
User (voice/text)
  -> LiveKit room
    -> LiveKit Agent (new experiment service)
      -> HelmUI API (server-side, authenticated)
        -> /v1/chat/runs (optional reasoning/run path)
        -> /v1/browser/sessions/* (Playwright mode)
        -> /v1/computer/sessions/* (KDE/Neo desktop mode)
        -> /v1/actions/* (approval status/create where allowed)
      <- SSE events / session DTOs / screenshots / errors
    <- spoken/status updates + optional data messages
```

Why this fits:
- Reuses HelmUI's existing session contracts and Target.md rules.
- Keeps Playwright and KDE/Selkies runtimes unchanged.
- Keeps secrets server-side (LiveKit agent never receives worker/KDE control tokens).
- Preserves approval/audit behavior for external side effects.

## 5. What the LiveKit agent should do

### MVP tools (Helm API wrappers)

| LiveKit tool | Helm API call | Purpose |
|---|---|---|
| `helm_open_browser_session` | `POST /v1/browser/sessions` (+ navigate if needed) | Open isolated web session |
| `helm_open_desktop_session` | `POST /v1/computer/sessions` | Open KDE/BrowserOS Neo desktop session |
| `helm_browser_action` | browser navigate/read/input/screenshot/control endpoints | Deterministic browser operation |
| `helm_desktop_action` | computer action/screenshot/observe/control endpoints | Deterministic desktop operation |
| `helm_get_session` | `GET /v1/browser/sessions/:id` or `/v1/computer/sessions/:id` | Poll/check state |
| `helm_take_control` / `helm_return_to_agent` | session control endpoints | Human handoff |
| `helm_request_action` / `helm_get_action` | action endpoints | Approval-gated side effects |

### Agent behavior rules

- Default to Browser mode for public web tasks; use Desktop mode when user asks for desktop/profile/logged-in/manual GUI/BrowserOS Neo.
- Never silently switch mode. Report incompatibility and ask/offer explicit switch.
- Never claim an external side effect completed unless Helm action/session evidence confirms it.
- If session is `human_control`, pause automation and report status.
- For risky actions (send email, calendar mutation, etc.), create/route through Helm approval; do not bypass.
- Return concise spoken updates: what opened, current URL/title/status, whether approval or human control is needed.

## 6. Phased experiment plan

### Phase 0 - Contract probe (no LiveKit code yet)
- Start HelmUI stack: `docker compose up -d --build` (add `--profile desktop` for KDE).
- Confirm machine-auth path for a sidecar (existing web session cookie + CSRF, or define a service-token design; do not expose internal worker tokens).
- Capture one happy-path request/response for: create thread, start chat run + read SSE, create browser session, create desktop session, screenshot, control handoff, action status.
- Exit: documented API contract and auth decision.

### Phase 1 - Standalone LiveKit operator (external)
- Create a small experiment agent (outside HelmUI codebase) using LiveKit Agents SDK (`AgentServer`/`AgentSession` style used in this workspace).
- Implement only 4 tools: open browser, open desktop, get session status, get screenshot.
- Hardcode/select compute mode explicitly per command.
- Exit: voice command opens a real Helm browser session and agent reports URL/status with screenshot evidence.

### Phase 2 - Human-in-loop + approvals
- Add control tools (`take_control`, `return_to_agent`) and approval-aware action tool.
- Agent announces "waiting for approval" / "human control active" states from Helm data.
- Exit: desktop/browser handoff works; no side effect executes without approval.

### Phase 3 - Realtime operator UX
- Stream Helm run/session progress to LiveKit via data messages and short TTS status updates.
- Optional: periodic screenshot thumbnails/frames for operator visibility (only with safe size/rate limits).
- Exit: one end-to-end voice-driven task completes with observable progress.

### Phase 4 - Productize (only after 1-3 pass)
- Design Helm-native integration: room/token endpoint, thread <-> room mapping, web mic/voice button, service auth, audit events.
- Implement in HelmUI only after explicit approval and a written step plan.

## 7. Success criteria

- Mode correctness: Browser uses Playwright worker; Desktop uses KDE/Neo control path; no silent switch.
- Human control works on the same session.
- Approval-gated actions remain gated and auditable.
- LiveKit operator can open/control a session and report grounded status from Helm responses.
- No `WORKER_TOKEN` / `KDE_CONTROL_TOKEN` exposed to browser/client/LLM prompt.

## 8. Risks / checks

- **Auth gap:** Helm auth is web-session/CSRF oriented; sidecar needs a safe machine-auth design before automation.
- **SSE lifecycle:** `/v1/chat/runs` streaming needs careful timeout/reconnect handling.
- **Desktop readiness:** Desktop profile requires KDE container, token, and BrowserOS/desktop availability.
- **Latency/ambiguity:** voice UX must distinguish "started", "running", "needs approval", and "done".
- **Scope creep:** keep MVP to session open/status/screenshot/control; do not merge full CopilotKit/UI refactor into the first LiveKit experiment.

## 9. First concrete experiment

Build one external LiveKit voice agent with this single happy path:

1. User says: "Open https://news.ycombinator.com in browser mode."
2. Agent calls Helm `POST /v1/browser/sessions`.
3. Agent polls `GET /v1/browser/sessions/:id` and fetches screenshot.
4. Agent replies with session id, URL/title/status, and confirms mode=`browser` (Playwright worker).

Then repeat for Desktop mode with a URL and confirm session mode/provider is KDE/desktop and screenshot comes from KDE control API.
