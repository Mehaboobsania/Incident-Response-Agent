# Incident Response Agent (IRA)

An AI-powered incident response assistant for on-call reliability engineers (SREs). Grounded in organizational memory (**Hindsight Engine**), IRA recalls past production incidents, ranks verified mitigations by empirical success rate, and flags dangerous anti-patterns before they cause cascading outages.

---

## Quickstart Guide

### Prerequisites
- **Node.js**: v20.9.0 or higher
- **npm**: v9.0.0 or higher
- **An LLM API key** (optional to launch the app, required for AI incident analysis)

---

### 1. Run the Web Application

From the root project directory:

```bash
# 1. Navigate to frontend directory
cd frontend

# 2. Install dependencies (first-time only)
npm install

# 3. Configure an LLM provider
cp .env.example .env.local
# Edit .env.local and set GROQ_API_KEY (recommended),
# or GEMINI_API_KEY / OPENAI_API_KEY.

# 4. Start the Next.js development server
npm run dev
```

On Windows PowerShell, replace `cp .env.example .env.local` with:

```powershell
Copy-Item .env.example .env.local
```

Open your browser and navigate to:
```
http://localhost:3000
```

`.env.local` is gitignored. Never commit real API keys. If no provider key is
configured, the app can start, but incident analysis returns an **LLM Not
Configured** response.

#### LLM providers

Set **one** of the following keys in `frontend/.env.local`:

| Provider | Required key | Common optional overrides |
| --- | --- | --- |
| Groq (recommended) | `GROQ_API_KEY` | `GROQ_MODEL`, `LLM_MODEL` |
| Google Gemini | `GEMINI_API_KEY` | `GEMINI_MODEL`, `LLM_MODEL` |
| OpenAI or an OpenAI-compatible service | `OPENAI_API_KEY` | `OPENAI_MODEL`, `OPENAI_BASE_URL`, `LLM_MODEL` |

See [`frontend/.env.example`](frontend/.env.example) for a starting template.
Provider selection checks Groq first, then Gemini, then OpenAI.

---

### 2. Run in Production Mode

To create an optimized production build and serve it:

```bash
cd frontend
npm run build
npm start
```

Keep the same LLM provider variables available in `.env.local` or in the
production environment.

---

### 3. Run the Backend Test Suite

To test the Hindsight memory engine, mitigation ranking, and divergence detection logic:

```bash
# Run from the project root
node tests/hindsight.test.js
```

To verify the optimized frontend build:

```bash
cd frontend
npm run build
```

---

### Project Structure

```text
frontend/   Next.js web application, API routes, and TypeScript Hindsight engine
engine/     Standalone JavaScript Hindsight engine and zero-memory baseline
tests/      Backend verification suite and isolated fixtures
data/       Local incident memory (SQLite / JSON persistence)
```

---

## Key Features

- **Live Triage Console**: Ingest production alerts, inspect telemetry metrics (connections, CPU, memory, queue depth), and view matched historical postmortems.
- **Verified Mitigations & Anti-Patterns**: Surfaces commands that resolved previous incidents and explicitly warns against steps that caused outages (e.g. cold restart thundering herds).
- **Telemetry Divergence Detection**: Detects "deceptive twin" incidents where surface symptoms match a past issue but telemetry indicates a different root cause.
- **Memory vs Baseline Comparison**: Side-by-side evaluation contrasting a zero-memory generic AI with the Hindsight-augmented agent (demonstrating ~93% MTTR reduction).
- **Incident Archive & Ingestion**: Browse historical postmortems or ingest new incident outcomes into long-term memory.
