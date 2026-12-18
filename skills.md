# Scholar Sphere AI — Agent & Developer Skills Runbook

**Project:** `scholar-sphere-ai` (Scholar Sphere AI)  
**Stack:** React 19 + Vite 6 + Tailwind CSS v4 + Motion · Node.js / Express 4 · MongoDB Atlas (+ RAM fallback) · Google Gemini API (`@google/genai`) · Vercel Serverless

This file documents the core engineering workflows, architectural invariants, security controls, and verification procedures for **Scholar Sphere AI**. It serves both human contributors and AI coding agents operating in this repository.

---

## 1. Repository Architecture & Critical Mirror Invariant

The application runs either locally via `backend/server.js` (with Vite middleware in development or static `dist/` in production) or as a Vercel serverless API via `api/index.js` -> `api/server.js`.

| Path | Role |
|---|---|
| `src/App.jsx`, `src/lib/state-context.jsx` | SPA shell, `StateProvider`, JWT session state, `scholar_sphere_*` storage |
| `src/components/Auth.jsx` | Centered Sign In / Create Account form + quick-fill demo (`scholar` / `scholar123`) |
| `src/components/Sidebar.jsx` | CSS-width collapsible navigation, active PDF switcher, `[1]–[4]` / `[m]` shortcuts |
| `src/components/Overview.jsx` | KPI counters, Scholar Tiers, weekly page bars, 24-day heatmap, drill-down modals |
| `src/components/Upload.jsx` | Drag-and-drop PDF upload (`<=20 MB`), Base64 encoding, 4-step pipeline UI |
| `src/components/Quiz.jsx` | `1–20` Q configurator, mixed MCQ (`10 pts`) & Short-Answer (`15 pts`), scorecard |
| `src/components/Chat.jsx` | SSE streaming Q&A, `[Source i]` expandable citations, `Esc` clear |
| `backend/server.js`, `api/server.js` | Express API routes, auth, rate limiters, PDF ingestion, SSE chat, quiz generator |
| `backend/lib/splitter.js`, `api/lib/splitter.js` | `RecursiveCharacterTextSplitter` with page-aware `splitPages()` |
| `backend/lib/vector-db.js`, `api/lib/vector-db.js` | `VectorDB` (`LocalVectorDB` alias): L2 `Float32Array` cosine + BM25 + RRF + LRU caches |
| `backend/test-rag.js` | Automated 12-assertion backend RAG & VectorDB test suite (`npm test`) |

> **Critical Invariant — Dual Mirror Sync:** `backend/server.js`, `backend/lib/splitter.js`, and `backend/lib/vector-db.js` must stay **identical** to `api/server.js`, `api/lib/splitter.js`, and `api/lib/vector-db.js`. Whenever you modify backend logic, update both copies and verify parity with `git diff --no-index`.

---

## 2. Core Engineering Skills & Pipelines

### Skill A — PDF Ingestion & Page-Aware Chunking (`POST /api/ingest`)
- **Validation Limits:**
  - Client (`Upload.jsx`): `.pdf` MIME/extension and max `20 MB`.
  - Server (`server.js`): `express.json({ limit: "20mb" })`, decoded buffer `<= 25 MB`, `MAX_PAGES = 150`.
- **Serverless Polyfills:** Top of `server.js` defines `globalThis.DOMMatrix` and `globalThis.DOMPoint` so `pdf-parse` (`1.1.1`) executes cleanly in Node/Vercel without browser globals.
- **Page Attribution:** Custom `pagerender` callback inspects `item.transform[5]` for line breaks and records 1-based `pageIndex`.
- **Splitting:** `RecursiveCharacterTextSplitter` uses `chunkSize = 800`, `chunkOverlap = 150`, and separators `["\n\n", "\n", ". ", " ", ""]`, splitting each page independently via `splitPages()`.
- **Batch Embeddings:** `BATCH_SIZE = 8` concurrent calls via `generateChunkEmbedding()` using `text-embedding-004` with fallback to `embedding-001`.

### Skill B — Hybrid Vector-Lexical Search & Dual Persistence (`VectorDB`)
- **Dual Persistence:** Connects to MongoDB Atlas (`users`, `documents`, `chunks` collections) when `MONGODB_URI` (or `MONGO_URI` / `MONGODB_URL`) is reachable; otherwise falls back automatically to `InMemoryUserStore` (`max 5000` users) and `InMemoryDocStore` (`maxDocs = 50`).
- **Caches:** `queryEmbeddingCache` (LRU `500`), `queryResultCache` (LRU `200`). Invalidated on `addDocument()` and `deleteDocument()`.
- **Hybrid Scoring (`similaritySearch`, `topK = 4`):**
  1. **Dense Cosine:** L2-normalized `Float32Array` dot product (`denseWeight = 0.7`).
  2. **Sparse BM25:** Inverted index over stopword-filtered lowercase tokens with `k1 = 1.2`, `b = 0.75`, and Lucene IDF (`sparseWeight = 0.3`).
  3. **Reciprocal Rank Fusion:** `rrf = (0.7 / (60 + denseRank)) + (bm25 > 0 ? 0.3 / (60 + sparseRank) : 0)` (`K_RRF = 60`).
  4. **Confidence Telemetry:** `Math.min(1, Math.max(0, denseSim * 0.75 + (bm25Sim > 0 ? 0.25 : 0)))`.

### Skill C — Grounded Streaming Chat & Quiz Synthesis
- **Model Fallback Chains:** Both `generateContentWithFallback` and `generateContentStreamWithFallback` try `gemini-2.0-flash` -> `gemini-1.5-flash` -> `gemini-1.5-flash-8b`.
- **SSE Chat (`POST /api/chat`):**
  - Streams `sources` event (with `retrievalTimeMs` and `retrievalMethod`), followed by `token` events and `done`.
  - Initialize `let isClosed = false` with `req.on("close", ...)` **before** any early return (including `searchResults.length === 0`) to avoid ReferenceErrors on client disconnect.
  - Uses `temperature = 0.1`, `maxOutputTokens = 1024`, and mandatory exact abstention fallback if context is insufficient.
- **Structured Quiz (`POST /api/quiz`):**
  - Clamps `count` to `[1, 20]`, samples up to `20` stored chunks, and enforces a `@google/genai` `Type.OBJECT` `responseSchema` (`temperature = 0.3`).
  - Multiple-choice (`10` pts default, `4` options) and short-answer (`15` pts default, self-graded Full/Partial/Incorrect in `Quiz.jsx`).

### Skill D — Security & Prompt-Injection Guardrails
- **Rate Limiters (`SEC-002`):** In-memory IP limiters per 15-minute window: `registerLimiter` (`15`), `loginLimiter` (`30`), `apiLimiter` (`120`).
- **Anti-Injection (`SEC-003`):** Sanitizes `</?untrusted_document_context>` and `</?document_excerpt>` tags to `[tag_disarmed]` and encapsulates retrieved text inside XML boundaries with strict data-only instructions.
- **CORS & Headers (`SEC-005`, `SEC-006`):** Supports comma-separated `ALLOWED_ORIGINS`, sets `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, `Permissions-Policy`, and production HSTS.
- **Auth & Secrets:** Passwords hashed via `bcryptjs` (cost `10`); JWTs signed (`24h` default via `JWT_EXPIRES_IN`). Missing `JWT_SECRET` triggers fatal exit when `NODE_ENV=production` and generates an ephemeral 256-bit key in dev.

### Skill E — Frontend UI & Unslop Design Standards
- **Theme:** `#07080B` base, `#0B0D13` / `#0E1117` surfaces, single `#00FF66` emerald primary accent, zinc neutrals, `Inter` + `JetBrains Mono`. Avoid neon glows, purple gradients, gradient text, uppercase badge clutter, or emoji UI labels.
- **Sidebar Transitions:** Animate width smoothly with CSS `transition-[width]` and `max-w` / `opacity` fades on text containers instead of unmounting DOM nodes mid-transition.
- **Storage Keys:** Client state persists under `scholar_sphere_token`, `scholar_sphere_user`, `scholar_sphere_chat_history_<userId>`, `scholar_sphere_quiz_scores_<userId>`, and `scholar_sphere_sound`.

---

## 3. Environment Configuration

| Variable | Required | Default / Notes |
|---|---|---|
| `GEMINI_API_KEY` | Yes (AI) | Aliases: `GOOGLE_API_KEY`, `GEMINI_KEY` |
| `MONGODB_URI` | Prod DB | Aliases: `MONGO_URI`, `MONGODB_URL`; falls back to RAM store if unreachable |
| `JWT_SECRET` | Yes (Prod) | Ephemeral 256-bit random hex in dev; required in `NODE_ENV=production` |
| `JWT_EXPIRES_IN` | No | `"24h"` |
| `PORT` | No | `3000` |
| `ALLOWED_ORIGINS` | No | Comma-separated CORS origin allowlist |
| `DISABLE_HMR` | No | Set `"true"` to disable Vite HMR / file watching |

---

## 4. Antigravity Workspace Skills

This repository includes dedicated Antigravity skills under `.agents/skills/`:
- **`.agents/skills/scholar-sphere-dev/SKILL.md`** — Project-specific development, dual-mirror sync, and verification runbook.
- **`.agents/skills/security-audit/SKILL.md`** — Security review and vulnerability audit workflow.
- **`.agents/skills/unslop/SKILL.md`** — UI polish and anti-AI-slop design standards.

---

## 5. Verification Commands

Run all three checks before committing changes:

```bash
# 1. Verify backend/ and api/ mirror parity (expected: no diff output)
git diff --no-index backend/server.js api/server.js
git diff --no-index backend/lib/vector-db.js api/lib/vector-db.js
git diff --no-index backend/lib/splitter.js api/lib/splitter.js

# 2. Build production frontend bundle (expected: 0 errors)
npm run build

# 3. Run RAG & VectorDB test suite (expected: 12 passed, 0 failed)
npm test
```
