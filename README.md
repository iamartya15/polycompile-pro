<div align="center">
  <h1>PolyCompile Pro</h1>
  <p><strong>A universal online compiler: 13 languages + a web playground in one Monaco workspace, with a real compiler visualizer and Gemini AI tools</strong></p>

  [![Live Demo](https://img.shields.io/badge/Live%20Demo-polycompile--pro.onrender.com-brightgreen)](https://polycompile-pro.onrender.com)
  [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
  ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
  ![React](https://img.shields.io/badge/React-19-61dafb?logo=react&logoColor=black)
  ![Node.js](https://img.shields.io/badge/Node.js-20+-339933?logo=nodedotjs&logoColor=white)
  ![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
</div>

<br />

| | |
|---|---|
| **Live website** | https://polycompile-pro.onrender.com |
| **Repository** | https://github.com/iamartya15/polycompile-pro |
| **Full demo video** | [Watch the 25-second walkthrough (MP4)](https://drive.google.com/file/d/1Ku82YYnos4PmAZ9VC8CBMFNrzPUKDh3P/view) |
| **All README media** | [Screenshots, GIF and video (Google Drive folder)](https://drive.google.com/drive/folders/163veT0UyGYSh68-0YoqgZcFfMsUn3lXT) |

PolyCompile Pro is a universal online compiler: write code in 13 languages in one Monaco editor, run it through a real code-execution provider (Judge0 CE by default) via a local Node backend, visualize real compiler phases for JavaScript/TypeScript, and use Gemini-powered AI tools (error explanation, code explanation, conversion, complexity, flowcharts) — with honest status everywhere: nothing is simulated, and unverified features say so.

This README documents everything in the project, feature by feature, **including what does not work**, verified on **7 December 2026**: the live site and its API were exercised directly (health, languages, and real code executions), and the UI screenshots were captured from a **local run of this same code** because the capture sandbox could not open the live site in a browser (see the screenshot note in the gallery). The live API checks are listed with their actual results below.

**Status legend:** ✅ Working (verified) · ⚠️ Partial / with conditions · ❌ Not working / not available

---

## Table of contents

1. [Demo video and animated tour](#demo-video-and-animated-tour)
2. [Feature list A–Z](#feature-list-az)
3. [Screenshots](#screenshots)
4. [What works (verified)](#what-works-verified-7-dec-2026)
5. [What does NOT work / partial](#what-does-not-work--partial-honest-list)
6. [API reference](#api-reference)
7. [Architecture](#architecture)
8. [Tech stack](#tech-stack)
9. [Run it locally](#run-it-locally)
10. [Environment variables](#environment-variables)

---

## Demo video and animated tour

**Walkthrough video (25 seconds, MP4):** workspace → AST (Python tokens) → AST (JavaScript tree) → AI Copilot → Templates → Saved projects → Web Playground live preview.

▶️ **[Watch / download the walkthrough](https://drive.google.com/file/d/1Ku82YYnos4PmAZ9VC8CBMFNrzPUKDh3P/view)** · [Direct MP4 link](https://drive.google.com/uc?export=view&id=1Ku82YYnos4PmAZ9VC8CBMFNrzPUKDh3P)

### Animated tab tour (GIF)

<img src="https://drive.google.com/uc?export=view&id=1RPlTu9saU0zGA2BWOUFuKd5jN5UeIVdR" alt="PolyCompile Pro tab tour: Terminal, AST, AI Copilot, Web Preview, Templates" width="880" />

---

## Feature list A–Z

| Feature | What it does | Status |
|---|---|---|
| Live website | The full app served from Render; homepage returned HTTP 200 on 7 Dec 2026 | ✅ |
| Health & languages API | `GET /api/v1/health` and `GET /api/v1/languages` respond live; languages returns all 14 registry entries with provider mappings | ✅ |
| Monaco editor workspace | Syntax highlighting, line numbers, bracket matching, minimap, Ctrl+Enter to run, font-size setting, dark/light theme. The workspace UI is verified; in this session's screenshots the editor pane itself shows its "Loading..." state because the sandbox could not fetch Monaco's CDN — see the gallery note | ⚠️ |
| Code execution — Python | Verified live 7 Dec 2026 via Judge0 CE: starter-style program printed its output, exit code 0 (Python 3.13.2) | ✅ |
| Code execution — JavaScript | Verified live 7 Dec 2026 (Node.js 22.08.0), exit code 0 | ✅ |
| Code execution — C++ | Verified live 7 Dec 2026 (GCC 14.1.0), exit code 0 | ✅ |
| Code execution — other 10 languages | C, Java, TypeScript, Go, Rust, PHP, Ruby, Kotlin, Swift, C#: all 13 languages passed real starter-program smoke tests via Judge0 on 2026-10-28 (recorded in `docs/LANGUAGE-SMOKE-TESTS.md`), but they were not re-executed in the 7 Dec 2026 session | ⚠️ |
| Stdin forwarding | Verified live 7 Dec 2026: a Python program reading `input()` received the supplied stdin and printed it back | ✅ |
| Terminal / output panel | Run results with stdout / stderr / compiler diagnostics / execution details, clear + retry, stale-result protection via run sequence numbers | ✅ |
| Web Playground (HTML/CSS/JS) | Multi-tab web playground with a real-time sandboxed live preview — verified in the local run: the starter page renders and updates in the preview pane | ✅ |
| Templates library | Web & app starters (landing page, portfolio, login card, analytics dashboard) and algorithm starters, loadable into the workspace — verified in the local run | ✅ |
| Snippets library | Per-language code snippets (sorting, algorithms, patterns) in the client code; present in the UI code but not separately screenshot-verified | ⚠️ |
| Projects & Saved (localStorage) | Create/rename/delete programs and files, recent programs and settings, all in browser localStorage, surviving refresh — Saved tab verified in the local run | ✅ |
| Project export / import | Download the current file; validated project export/import using the shared Zod schema | ✅ |
| Command palette & settings | Quick actions & search in the header, settings modal (font size, theme); visible in the UI, not opened during screenshot capture | ⚠️ |
| Dark / light theme | Theme toggle in the header, persisted; the dark theme is screenshot-verified, the light theme was not toggled during this capture session | ⚠️ |
| Visualizer — lexical tokens | A real scanner producing tokens with line/column positions for all languages (display-capped) — verified: Python starter produced 27 tokens, JavaScript 52 | ✅ |
| Visualizer — AST (JS/TS) | A genuine AST from the TypeScript compiler API, with real parse diagnostics — verified: the JavaScript AST tree renders node by node | ✅ |
| Visualizer — conceptual IR | A documented three-address-style transformation for a *limited subset* of top-level JS/TS statements, labelled "conceptual" in the UI; code-verified, not separately screenshotted | ⚠️ |
| Visualizer — other languages | No AST/IR for other languages; the app shows an explicit "not implemented for this language" message (Python shows tokens only) instead of faking a tree | ❌ |
| AI: Explain Code | Backend-mediated Gemini explanation, click-triggered only. The live server reports Gemini configured, but on 7 Dec 2026 the endpoint returned `AI_PROVIDER_ERROR` on repeated attempts | ⚠️ |
| AI: Explain Error | Same Gemini route family; implemented and rate-limited, but live generation was erroring at verification time (see above) | ⚠️ |
| AI: Convert | AI conversion between languages, labelled AI-generated and **not verified**; live generation was erroring at verification time | ⚠️ |
| AI: Complexity | AI time/space estimate, labelled as an estimate; live generation was erroring at verification time | ⚠️ |
| AI: Flowchart | Flowchart JSON validated against a Zod node/edge schema before rendering (as DOM, never raw HTML); live generation was erroring at verification time | ⚠️ |
| Code formatting | Real for JS/TS/HTML (Monaco's formatter); an honest in-app "not available" message for other languages | ⚠️ |
| Security & validation | Zod validation on every endpoint (a malformed live request returned `VALIDATION_ERROR`), CORS allowlist, per-IP rate limits (60/min execute, 20/min AI), size caps, concurrency cap 3, upstream timeouts; user code is never executed in the Express process | ✅ |
| Test suite | Vitest unit tests with mocked providers. Fresh run 7 Dec 2026: client 6/6 passed, server 13/14 passed (one Judge0 multi-file mapping test failed — see the honest list) | ⚠️ |
| Piston execution provider | Adapter is code-complete, but the public Piston API became whitelist-only on 2026-02-15 (`POST /execute` returns HTTP 401 for non-whitelisted callers), so Judge0 CE is the default; Piston works only with a whitelisted/self-hosted instance | ❌ |
| Multi-file execution on Judge0 | With the default Judge0 provider only a single file is executed; extra files are rejected with a clear error, never silently dropped. Multi-file needs a whitelisted/self-hosted Piston | ❌ |
| Accounts / cloud sync | No accounts and no server-side project storage; projects live in the browser only | ❌ |

**Counts: ✅ 14 · ⚠️ 13 · ❌ 4 (31 features)**

---

## Screenshots

*Captured 7 Dec 2026 from a **local run of this repository's code** (production build served by its own Express server). The capture sandbox's browser could not reach external websites, so the live site itself could not be photographed from here; the live deployment was instead verified directly through its API (results in the next section). One visible effect: Monaco loads from the jsDelivr CDN, which the sandbox also could not reach, so the editor pane shows its "Loading..." state in these captures while every other panel works. On the live site and any normal browser, Monaco loads and the editor is fully usable. Click any screenshot to open the full-resolution file.*

#### Workspace — Python (Terminal tab)
Language bar (14 entries), project files sidebar, editor pane and the Terminal panel: "Press Ctrl+Enter or click Run to execute program." ✅ UI verified locally; execution verified live via API

<a href="https://drive.google.com/file/d/1ZQgXgbXoIzbqFXAA2hl8DYjkxtSjZnqo/view"><img src="https://drive.google.com/thumbnail?id=1ZQgXgbXoIzbqFXAA2hl8DYjkxtSjZnqo&sz=w1280" alt="PolyCompile Pro workspace" width="880" /></a>

#### AST tab — Python lexical tokens
Phase 1 tokens for the Python starter (27 tokens), with the app's own honest notice: "Python: lexical tokens are real, but AST/IR visualization is not implemented yet." ✅

<a href="https://drive.google.com/file/d/1M57mMm_37NghYaRYdP2M9dAqLPgPKMhM/view"><img src="https://drive.google.com/thumbnail?id=1M57mMm_37NghYaRYdP2M9dAqLPgPKMhM&sz=w1280" alt="AST tab with Python tokens" width="880" /></a>

#### AST tab — JavaScript tokens + real AST
Phase 1 tokens (52) and the Phase 2 Abstract Syntax Tree from the TypeScript compiler API: SourceFile → ExpressionStatement → CallExpression → … ✅

<a href="https://drive.google.com/file/d/1O1gDdAim2HGokN0aoK6erleqxsWhHs0N/view"><img src="https://drive.google.com/thumbnail?id=1O1gDdAim2HGokN0aoK6erleqxsWhHs0N&sz=w1280" alt="AST tab with JavaScript AST" width="880" /></a>

#### AI Copilot panel
Explain Code, Explain Error, Time & Space (O), Flowchart and Convert controls — "Gemini AI Copilot runs directly through your local backend. Click-triggered, never on keystrokes." ⚠️ live generation erroring at verification time (see honest list)

<a href="https://drive.google.com/file/d/10J9ry9wZSkegRkXzbcrNn__fWfWc-nK-/view"><img src="https://drive.google.com/thumbnail?id=10J9ry9wZSkegRkXzbcrNn__fWfWc-nK-&sz=w1280" alt="AI Copilot panel" width="880" /></a>

#### Templates library
Web & app starters and algorithm starters (Fibonacci Generator, Binary Search, …), loadable into the workspace. ✅

<a href="https://drive.google.com/file/d/16V8NzrrdCJhSUtGSU3pbBMf7BxudBz-n/view"><img src="https://drive.google.com/thumbnail?id=16V8NzrrdCJhSUtGSU3pbBMf7BxudBz-n&sz=w1280" alt="Templates library" width="880" /></a>

#### Saved projects
Programs saved in browser localStorage, with Export / Import at the bottom of the sidebar. ✅

<a href="https://drive.google.com/file/d/1oAxwiOqPcJlJAbpgjuKL_kRXw9TFl_2-/view"><img src="https://drive.google.com/thumbnail?id=1oAxwiOqPcJlJAbpgjuKL_kRXw9TFl_2-&sz=w1280" alt="Saved projects" width="880" /></a>

#### Web Playground — sandboxed live preview
The HTML/CSS/JS starter ("Welcome to Web Playground") rendering live in the sandboxed preview pane. ✅

<a href="https://drive.google.com/file/d/154ZQIpqRpFdQidZNlq3UaCweW3zaRXcB/view"><img src="https://drive.google.com/thumbnail?id=154ZQIpqRpFdQidZNlq3UaCweW3zaRXcB&sz=w1280" alt="Web Playground live preview" width="880" /></a>

---

## What works (verified, 7 Dec 2026)

| # | Feature | Evidence |
|---|---------|----------|
| 1 | Live website loads | `GET https://polycompile-pro.onrender.com/` → HTTP 200 |
| 2 | Health API | `GET /api/v1/health` → `{"ok":true,"service":"polycompile-pro-server","provider":"judge0","geminiConfigured":true,"geminiModel":"gemini-3.5-flash-lite"}` |
| 3 | Languages API | `GET /api/v1/languages` → 14 entries (html playground + 13 languages) with resolved Judge0 mappings |
| 4 | Execute Python (live) | `POST /api/v1/execute` → status success, stdout "Hello, PolyCompile!", Python 3.13.2, exit code 0 |
| 5 | Execute JavaScript (live) | Success, Node.js 22.08.0, exit code 0 |
| 6 | Execute C++ (live) | Success, GCC 14.1.0, exit code 0 |
| 7 | Stdin forwarding (live) | Python `input()` program received stdin "Amartya" and printed "Hello, Amartya" |
| 8 | Request validation (live) | A malformed execute request returned `VALIDATION_ERROR` with field details |
| 9 | Visualizer tokens + JS AST | Local run screenshots: 27 Python tokens, 52 JS tokens, real AST tree |
| 10 | Web Playground preview | Local run: sandboxed live preview renders the starter page |
| 11 | Templates, Saved, AI panel UI | Local run screenshots above |
| 12 | Client unit tests | Fresh run: 6/6 passed |

## What does NOT work / partial (honest list)

| # | Item | Status | Detail |
|---|------|--------|--------|
| 1 | AI features (all five endpoints) | ⚠️ | The live server has Gemini configured (`geminiConfigured: true`), but `explain-code` and `complexity` returned `AI_PROVIDER_ERROR` on repeated attempts on 7 Dec 2026, so live AI generation is **not** verified working right now. The routes, validation, rate limits and error handling are implemented; without a key the routes return a clear `AI_NOT_CONFIGURED` instead of fake output. |
| 2 | Server unit tests | ⚠️ | Fresh run 7 Dec 2026: 13/14 passed. The failing test expects the Judge0 adapter to refuse multi-file submissions with `MULTI_FILE_UNSUPPORTED`; it received `PROVIDER_ERROR` instead. (The project's own report from 2026-10-28 recorded 14/14; this is the current state.) |
| 3 | Other 10 languages, today | ⚠️ | Only Python, JavaScript and C++ were re-executed live in this session. The other 10 rest on the 2026-10-28 smoke tests in `docs/LANGUAGE-SMOKE-TESTS.md` (13/13 passed then). |
| 4 | Public providers queue | ⚠️ | Judge0's public instance queues submissions; runs can take ~5–30 s and can be rate-limited. There is no SLA. |
| 5 | Formatting | ⚠️ | JS/TS/HTML only (Monaco limitation), reported honestly in-app. |
| 6 | Visualizer beyond JS/TS | ❌ | AST/IR is JS/TS-only; Python shows tokens only; other languages show an explicit "not implemented" message. |
| 7 | Piston execution | ❌ | Public Piston is whitelist-only since 2026-02-15 (HTTP 401 on execute). The adapter is included for whitelisted/self-hosted instances only. |
| 8 | Multi-file on Judge0 | ❌ | Single-file only on the default provider; extra files are rejected with a clear error. Java's main class must be `Main`; C# uses a Mono runtime on both providers. |
| 9 | Accounts / cloud sync | ❌ | Browser storage only; no accounts, no self-hosted sandbox. |
| 10 | Editor pane in this session's screenshots | ⚠️ | A capture-environment limitation, not an app bug: Monaco's CDN was unreachable from the sandbox, so captures show the editor's loading state. The live site serves the app with a CSP that allows that CDN, and the API/UI around the editor were verified as listed above. |

---

## API reference

Base URL (live): `https://polycompile-pro.onrender.com/api/v1`

| Endpoint | What it does | Status |
|----------|--------------|--------|
| `GET /health` | Service status, active execution provider, whether Gemini is configured | ✅ verified live |
| `GET /languages` | All registry languages with live-discovered provider runtimes/versions | ✅ verified live |
| `POST /execute` | Run code via the configured provider (Judge0 CE default); body: language, code, optional stdin and files | ✅ verified live (Python, JS, C++, stdin) |
| `POST /ai/explain-error` | Gemini explanation of compiler/runtime errors | ⚠️ provider error at verification |
| `POST /ai/explain-code` | Gemini code explanation | ⚠️ provider error at verification |
| `POST /ai/convert` | Gemini conversion to another language; response is labelled AI-generated and unverified | ⚠️ provider error at verification |
| `POST /ai/complexity` | Gemini time/space estimate, labelled as an estimate | ⚠️ provider error at verification |
| `POST /ai/flowchart` | Gemini flowchart, Zod-validated node/edge JSON | ⚠️ provider error at verification |

Execution and AI routes are rate-limited and, when `DEMO_ACCESS_TOKEN` is configured on the server, require it as a Bearer token. The frontend never calls Judge0/Piston or Gemini directly, and no API key ever reaches the browser. User code is **never executed** in the Express process (no eval, no Function, no shell) — it only runs inside the provider's sandbox.

## Architecture

```mermaid
flowchart LR
  Browser["React + Monaco client<br/>localhost:5173"] -->|"/api/v1 (Vite proxy)"| Server["Express + TypeScript server<br/>localhost:4000"]
  Server -->|"POST /submissions (discovered language_id)"| Judge0["Judge0 CE API<br/>ce.judge0.com (default)"]
  Server -.->|"optional, whitelisted/self-hosted"| Piston["Piston API"]
  Server -->|"@google/genai SDK (key in server .env only)"| Gemini["Gemini API"]
  Browser --- LS["localStorage<br/>projects + settings"]
```

```
polycompile-pro/
  client/   React + TS + Vite + Tailwind + Monaco (src/components, src/lib)
  server/   Express + TS (src/routes, src/services/execution, src/services/gemini, src/middleware, src/config)
  shared/   Language registry + Zod schemas + types used by both sides
  legacy/   The original single-file prototype, preserved
  docs/     Audit, correction and final reports, language smoke tests
  tests/    (package-level tests live beside the code: server/src/*.test.ts, client/src/lib/*.test.ts)
```

The language registry in `shared/src/languages.ts` lists all 13 languages plus the HTML/CSS/JS web playground, with both providers' mappings. The server re-discovers runtimes at runtime and the UI chips show the actually-resolved version; a language whose runtime disappears is flagged, not silently claimed.

## Tech stack

- **Frontend:** React 19 + TypeScript + Vite, Tailwind CSS 4, Monaco Editor (`@monaco-editor/react`), Lucide icons, react-markdown.
- **Backend:** Node.js + Express 4 + TypeScript, Zod validation, CORS allowlist, per-IP rate limiting.
- **Execution:** Judge0 CE (default, public instance, no key needed) with a Piston adapter for whitelisted/self-hosted instances.
- **AI:** Google Gemini via the official `@google/genai` SDK, server-side only.
- **Hosting:** Render (single web service; the Express server serves the built client in production), configured by `render.yaml`.
- **Tests:** Vitest + supertest (providers mocked in unit tests; a separate integration suite runs against the real provider).

## Run it locally

Prerequisites: Node.js 20+. Internet access is needed for code execution (Judge0) and AI (Gemini) — the UI and backend run locally, execution and AI do not.

```bash
git clone https://github.com/iamartya15/polycompile-pro.git
cd polycompile-pro
npm install
# Optional, for AI features: copy .env.example to .env and set GEMINI_API_KEY
# (from Google AI Studio: https://aistudio.google.com/apikey)
npm run dev        # builds shared, then server :4000 + client :5173
# Open http://localhost:5173 and check the header shows "Backend connected".
```

| Command | What it does |
|---|---|
| `npm run dev` | Build shared, run server (watch) + client together |
| `npm run build` | Build shared, server (tsc) and client (vite) for production |
| `npm run typecheck` | Type-check server + client |
| `npm test` | Unit tests (external providers mocked) |
| `npm run test:integration -w @polycompile/server` | Real-provider integration tests (needs internet) |

Judge0's public CE instance needs no key. Gemini is optional: without a key, every AI button returns a clear "AI not configured" message and the rest of the app works normally.

## Environment variables

Set in `.env` (see `.env.example`; never commit a real `.env`): `PORT`, `CLIENT_ORIGIN`, `EXECUTION_PROVIDER` (`judge0` default, or `piston`), `EXECUTION_API_URL`, `EXECUTION_API_KEY`, `GEMINI_API_KEY`, `GEMINI_MODEL` (default `gemini-flash-latest`), `EXECUTION_TIMEOUT_MS` (default 90000 — the free public provider queues submissions; the Stop button cancels), `MAX_SOURCE_BYTES`, `MAX_STDIN_BYTES`, `MAX_OUTPUT_BYTES`, and optionally `DEMO_ACCESS_TOKEN` / `EXPOSE_DIAGNOSTICS` for public sharing (see the security notes in `docs/`).

## Troubleshooting

- Header says "Backend unreachable": the server isn't running — use root `npm run dev`, or check `http://localhost:4000/api/v1/health`.
- Run returns PROVIDER_UNAVAILABLE / PROVIDER_RATE_LIMITED: no internet, or the provider is down/rate-limiting (public instances have limits — wait and retry). If you switched to Piston and get PROVIDER_AUTH_REQUIRED, that instance is not whitelisted.
- AI returns AI_NOT_CONFIGURED: set `GEMINI_API_KEY` in `.env` and restart.
- Java error about class name: your public class must be `Main` in `Main.java`.

---

## Author

**Amartya Kushwaha** — final-year B.Tech CSE (AI & ML), R.R. Institute of Modern Technology, Lucknow.

- GitHub: [@iamartya15](https://github.com/iamartya15)
- LinkedIn: [Amartya Kushwaha](https://www.linkedin.com/in/amartya-kushwaha-70204832b)

## License

MIT — see [LICENSE](LICENSE).

---

*Screenshots and the walkthrough video in this README were captured on 7 December 2026 from a local run of this repository's code and are hosted in a [public Google Drive folder](https://drive.google.com/drive/folders/163veT0UyGYSh68-0YoqgZcFfMsUn3lXT) because this repository's upload path does not accept image binaries. The live deployment was verified the same day through its API (health, languages, and real executions in Python, JavaScript and C++; AI endpoints returned a provider error and are marked ⚠️, not claimed as working). No code or site files were changed for this README — documentation only.*
