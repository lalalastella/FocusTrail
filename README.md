<div align="center">

# FocusTrail

**An ADHD-friendly, local-first AI productivity and adaptive workflow recovery system.**

Break any task into steps → monitor real-time desktop activity with context-sensitive Gemma 4 classification → recover when plans change.

**[Live Web Demo ↗](https://focus-trail.vercel.app/) · [ADTI Assessment ↓](#design-motivation--adti) · [Quick Start ↓](#quick-start)**

![React](https://img.shields.io/badge/React-19.2-61DAFB?logo=react&logoColor=white&style=flat-square)
![Vite](https://img.shields.io/badge/Vite-7.3-646CFF?logo=vite&logoColor=white&style=flat-square)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=node.js&logoColor=white&style=flat-square)
![Desktop Monitor](https://img.shields.io/badge/Monitor-macOS%20%7C%20Windows-0F172A?style=flat-square)
![Gemma](https://img.shields.io/badge/AI-Gemma_4_E2B-4285F4?logo=google&logoColor=white&style=flat-square)
![Local](https://img.shields.io/badge/Inference-Local_First-16A34A?style=flat-square)

<sub>Founder &amp; Software Engineer: Stella (Yuxuan) Jiang<br/>Recognition: UCI Startup Fund · Top 5 of 50 Projects, Alibaba OPC</sub>

</div>

---

> **Web demo** · Try task breakdown, Focus Mode and adaptive recovery in your browser. Focus Companion alerts are simulated. Live desktop monitoring requires the local macOS or Windows agent.

## Design Motivation & ADTI

FocusTrail is designed around executive functioning challenges commonly associated with ADHD. Task decomposition reduces the friction of getting started, Focus Mode narrows attention to one actionable step, and adaptive recovery helps users resume work after interruptions.

I designed the [**ADTI assessment ↗**](https://focustrail-adti.jyxsju.chatgpt.site/) around four dimensions — Attention Drift, Deadline Drive, Hyperfocus, and Direction Recovery. ADTI maps scores to 16 attention styles, each represented by a character. These characters shape how Focus Companion invites users to return to a task or revise their plan without judgment. ADTI is an exploratory product framework, not a clinical diagnostic tool.

<p align="center">
  <img src="public/screenshots/adti.png" width="760" alt="ADTI four-dimensional attention assessment and FBDR Rocket Dandelion persona"/>
  <br/><sub>ADTI score dimensions and one of 16 attention-style personas (FBDR · Rocket Dandelion).</sub>
</p>

## What it does

| Feature | Description |
|---|---|
| **Local Gemma Task Breakdown** | Type a goal or upload Word/PDF, screenshots, or handwritten photos; Gemma 4 breaks it into subtasks, each drill-downable into 3 more |
| **Focus Mode** | Work on one subtask at a time with a dedicated timer and controls to break it down further, regenerate steps, replan, or mark it complete |
| **Context-sensitive Focus Sentinel** | macOS/Windows agent samples the active window (2s by default); Gemma 4 classifies it as focus or distraction relative to your active task — the same YouTube video can be focus or distraction depending on what you're working on |
| **PrivacySurface Badge** | Live display of inference provider, cloud-call counter, and local/private status. Local rules check app names, domains and window-title keywords before activity classification |
| **Statistics & Rewards** | Track focus minutes, distraction time, streaks, and peak hours. A weighted focus score drives reward milestones. React listens for `stats.updated` over Server-Sent Events (SSE) at `/api/monitor/stream` |
| **Adaptive Recovery** | User-reviewed, constraint-aware proposals over a versioned task hierarchy; validated updates/deferments/insertions, completed-task protection, and snapshot-based undo |
| **Focus Companion** | A desktop companion inspired by ADTI’s 16 attention styles, with task-aware cues, simulated distraction alerts, and user-triggered recovery actions |
| **Classification Rules** | Edit which apps and domains count as focus or distraction from the Settings panel |
| **Quick Notes** | Persistent scratchpad beside the task canvas |
| **Calendar View** | Schedule tasks and browse history by date |

## Screenshots

**Home**
<p align="center">
  <img src="public/screenshots/home-main.png" width="760" alt="FocusTrail homepage with four ADTI character companions and multimodal task composer"/>
  <br/><sub>Start from one goal, a document, screenshot, or handwritten photo, with ADTI-inspired attention-style companions.</sub>
</p>

**Local Gemma Task Breakdown**
<p align="center">
  <img src="public/screenshots/breakdown-main.png" width="760" alt="FocusTrail task breakdown into three actionable steps"/>
  <br/><sub>Turn a broad goal into three actionable steps, then focus or break down any step again.</sub>
</p>

**Focus Mode**
<p align="center">
  <img src="public/screenshots/focus.png" width="760" alt="Hyper Focus Mode with timer and four task execution controls"/>
  <br/><sub>Single-task execution with timer, recursive breakdown, regeneration, recovery entry, and completion tracking.</sub>
</p>

**Activity Monitor & Focus Companion**
<p align="center">
  <img src="public/screenshots/monitor.png" width="149" alt="Local desktop monitor showing activity events"/>&nbsp;&nbsp;&nbsp;<img src="public/screenshots/felr-companion.png" width="597" alt="Focus Companion showing a simulated alert with Return now and Create recovery plan actions"/>
  <br/><sub>Activity timeline (left) · Focus Companion featuring FELR (Turning Kite), one of 16 ADTI characters (right).</sub>
</p>

**Adaptive Recovery — Constraint-Aware Replanning**
<p align="center">
  <img src="public/screenshots/adaptive-recovery.png" width="760" alt="Recovery constraints at left and validated recovery proposal at right"/>
  <br/><sub>Provide a disruption, available time, deadline, and must-keep tasks (left); review feasibility, bounded task adjustments, and the next step before applying changes (right). Shown with deterministic local rules.</sub>
</p>

**Statistics & Rewards**
<p align="center">
  <img src="public/screenshots/stats.png" width="279" alt="Daily focus analytics and streaks"/>&nbsp;&nbsp;&nbsp;<img src="public/screenshots/rewards.png" width="467" alt="Reward milestones tied to the weighted focus score"/>
  <br/><sub>Focus time, sessions and streaks (left) · Reward progress and upcoming milestones (right).</sub>
</p>

---

## How FocusTrail works

```mermaid
flowchart LR
    U["User goal / document / image"]

    subgraph UI["FocusTrail Experience"]
        VALIDATE["Proposal Validation<br/>Version · completed-task guards"]
        WEB["React Web App<br/>Task Canvas · Focus Mode"]
        COMPANION["Focus Companion<br/>Context cues · Recovery actions"]
        STATS["Live Stats<br/>Focus time · Streaks · Peak hours"]
    end

    subgraph CORE["FocusTrail Local Backend"]
        API["Express API"]
        PRIVACY["Privacy Filter<br/>Blocks sensitive app context"]
        SENTINEL["Focus Sentinel<br/>Context-aware classification"]
        RECOVERY["Adaptive Recovery<br/>Constraint-aware proposal"]
        SSE["Real-time SSE Stream"]
    end

    subgraph AI["Gemma Inference Router"]
        OLLAMA["Ollama + Gemma 4<br/>Local · Recommended"]
        TRANSFORMERS["Transformers<br/>Local · High RAM"]
        CLOUD["Google AI Studio<br/>Cloud fallback"]
        RULES["Deterministic Rules<br/>No-model fallback"]
    end

    subgraph DESKTOP["Desktop Activity Monitor"]
        MAC["macOS<br/>osascript · ioreg"]
        WIN["Windows<br/>PowerShell · Win32"]
        CONTEXT["Active app · Window title<br/>Browser domain"]
    end

    subgraph DATA["Local Data"]
        LOCAL["localStorage<br/>Tasks · Notes"]
        JSON["JSON Files<br/>Stats · Sessions · Rules"]
    end

    U --> WEB
    WEB -->|"Task breakdown request"| API
    API --> AI
    OLLAMA -.->|"preferred"| API
    TRANSFORMERS -.-> API
    CLOUD -.->|"fallback"| API
    RULES -.->|"final fallback"| API
    API -->|"3 actionable steps"| WEB

    MAC --> CONTEXT
    WIN --> CONTEXT
    CONTEXT --> PRIVACY
    PRIVACY --> SENTINEL
    SENTINEL -->|"Ollama / Google classification"| AI
    SENTINEL -->|"Focus / Distraction"| SSE

    SSE --> WEB
    SSE --> STATS
    WEB -.->|"Companion prototype cues"| COMPANION
    COMPANION -->|"User selects recovery"| RECOVERY
    WEB -->|"My plan changed"| RECOVERY
    RECOVERY --> AI
    RECOVERY --> VALIDATE
    VALIDATE -->|"User reviews and applies"| WEB

    WEB <--> LOCAL
    API <--> JSON

    classDef user fill:#fff7ed,stroke:#f97316,color:#431407,stroke-width:2px;
    classDef experience fill:#eff6ff,stroke:#3b82f6,color:#172554;
    classDef core fill:#f5f3ff,stroke:#8b5cf6,color:#2e1065;
    classDef ai fill:#ecfdf5,stroke:#10b981,color:#052e16;
    classDef desktop fill:#f8fafc,stroke:#64748b,color:#0f172a;
    classDef data fill:#fefce8,stroke:#ca8a04,color:#422006;

    class U user;
    class WEB,COMPANION,STATS,VALIDATE experience;
    class API,PRIVACY,SENTINEL,RECOVERY,SSE core;
    class OLLAMA,TRANSFORMERS,CLOUD,RULES ai;
    class MAC,WIN,CONTEXT desktop;
    class LOCAL,JSON data;
```

## Local-First Inference & Privacy

The same YouTube video can be relevant to a research task and distracting during a writing session. FocusTrail uses the active task to interpret desktop activity while limiting what reaches the model.

- **Context-aware monitoring** — The opt-in macOS or Windows agent reports the foreground app, window title, and browser domain when available. The hosted demo cannot read desktop activity.
- **Pre-inference filtering** — Each session snapshots local privacy rules. The backend skips events matching blocked apps, domains, or keywords before classification.
- **Local Gemma 4 inference** — Rules handle clear cases. For ambiguous activity, the classifier tries Gemma 4 through Ollama with the active task as context.
- **Cloud fallback and visibility** — If Ollama is unavailable or fails, a configured `GOOGLE_API_KEY` allows Google AI Studio to receive the task context and activity details that passed filtering. For local-only inference, use a local Ollama endpoint and leave the key unset. The Monitor panel shows provider status and a cloud-call counter.

[Privacy Filter](server/monitor/privacy.js) · [Activity Classifier](server/monitor/classifier.js) · [Inference Router](server/gemmaProvider.js)

## Adaptive Recovery Engine

When a plan becomes infeasible, FocusTrail generates incremental adjustments to a **versioned task hierarchy** using the active task, available time, deadline, and must-keep constraints. The engine separates model-generated proposals from deterministic validation and state updates.

- **Bounded proposal generation** — Gemma generates up to five structured operations (`update`, `defer`, `insert`), preserving the existing task hierarchy wherever possible.
- **Constraint-aware validation** — The engine validates operation types, target IDs, and plan versions, rejects changes to completed tasks and deferrals of must-keep tasks, and independently recomputes feasibility from the proposed changes.
- **Reversible state transitions** — User-approved changes increment `planVersion` and preserve a pre-change snapshot in local recovery history for undo.
- **Deterministic fallback** — When inference fails, rule-based shortening and deferral generate an alternative proposal and report when the remaining constraints cannot be satisfied.

[Proposal Generation](server/replan.js) · [Validation & Undo](src/utils/replan.js) · [Automated Tests](tests/replan.test.js)

---

## Quick Start

### Prerequisites

- Node.js 20.19+ or 22.12+ (Vite 7 compatibility)
- macOS or Windows (for the activity monitor; the rest works on any OS)
- **Recommended — Ollama** (local, runs on 8GB RAM): install from [ollama.com](https://ollama.com), then `ollama pull gemma4:e2b`
- **Alternative — Google AI Studio API key** (cloud dev fallback): set `GOOGLE_API_KEY` in `.env`
- Optional: Python 3.10+ and a local `google/gemma-4-E2B-it` model for direct Transformers inference (requires ~10GB RAM)

### 1. Clone and install

```bash
git clone https://github.com/lalalastella/FocusTrail.git
cd FocusTrail
npm install
cp .env.example .env
```

### 2. Set up Gemma inference

**Option A — Ollama (recommended, works on 8 GB RAM):**

```bash
# Install Ollama from https://ollama.com, then:
ollama pull gemma4:e2b
```

The server detects Ollama automatically on startup and uses it for both task breakdown and Focus Sentinel classification.

**Option B — Google AI Studio API (cloud dev fallback):**

Get a free API key from [aistudio.google.com](https://aistudio.google.com) and set it in `.env` (see step 3). The app will use this when Ollama is unavailable.

**Option C — Local Transformers (requires ~10 GB RAM):**

Uncomment `HF_TOKEN` in `.env` and set it to your Hugging Face token. The Bash subshell below exports the configuration for the Python downloader.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
(
  set -a
  source .env && npm run download:gemma
)
```

### 3. Configure environment

Open `.env` and configure your inference path:

```env
PORT=8787
VITE_API_BASE=http://localhost:8787

# Option A: Ollama (local, recommended)
GEMMA_OLLAMA_URL=http://localhost:11434
GEMMA_OLLAMA_MODEL=gemma4:e2b

# Option B: Google AI Studio API (cloud dev fallback)
# GOOGLE_API_KEY=your_key_here
# GOOGLE_GEMMA_MODEL=gemma-4-26b-a4b-it

# Option C: Local Transformers (high RAM required)
GEMMA_MODEL_ID=google/gemma-4-E2B-it
GEMMA_MODEL_DIR=./models/gemma-4-E2B-it
```

Task generation routes through available providers in order, **Ollama → Google AI Studio API → local Transformers → deterministic rules fallback**.

For local-only inference, leave Google credentials unset. With cloud fallback enabled, task content and activity context that passes the privacy filter may be sent to Google.

The `PrivacySurface` badge in the Monitor panel shows the active provider, whether inference is local, and a live cloud-call counter. In a local-only setup (Ollama), the counter stays at 0.

Upload intake supports text, Word/Office documents, PDFs, and native image inputs for screenshots or handwritten photos (`PNG`, `JPG/JPEG`, `WebP`, `BMP`, `GIF`, `TIFF`). Image uploads are decoded locally and passed to Gemma as pixels rather than through an OCR-only preprocessing step.

### 4. Start the backend

```bash
npm run server
```

### 5. Start the frontend

In a second terminal:

```bash
npm run dev
```

### 6. Open the app

Go to `http://localhost:5173`, open the **Monitor** panel, and toggle **Active Monitor** on. The desktop agent starts automatically.

---

## Web Demo deployment

Live Web Demo: **https://focus-trail.vercel.app/**

[Explore ADTI in English or Chinese](https://focustrail-adti.jyxsju.chatgpt.site/)

The public Web Demo deploys the existing Express API as a Vercel Function. In
production, when `VITE_API_BASE` is not configured, the frontend calls the
same-origin `/api` routes. Configure `GOOGLE_API_KEY` in Vercel to enable
model-backed generation. If the cloud API is unavailable, task breakdown and
adaptive recovery fall back to deterministic browser logic so the demo remains
usable.

```bash
VITE_WEB_DEMO=true npm run build
npm run preview
```

`vercel.json` contains the Vite build and SPA rewrite configuration for Vercel.
Optionally set `VITE_API_BASE` to use a separately hosted backend. Never expose
model credentials through a `VITE_` variable; server-side credentials belong in
Vercel Environment Variables. Focus monitoring remains a Desktop-only capability
because a public browser cannot read activity from other applications.

| Capability | Hosted browser demo | Local app + desktop agent |
|---|---|---|
| Task decomposition, focus timer, notes, recovery | Available; cloud-backed when configured, otherwise browser fallback | Available with local or configured inference and rules |
| Real-time OS activity capture and classification | **Not available** | Opt-in macOS/Windows agent required |
| Monitoring SSE and desktop-linked stats updates | **Not available in serverless demo** | Persistent local Express backend |
| Focus Companion distraction cues | Simulated prototype | Simulated prototype |

The hosted recovery demo can generate **deterministic** proposals; its output does not by itself demonstrate live Gemma 4 inference.

---

## Activity monitor (macOS and Windows)

Toggling **Active Monitor** on in the sidebar:

1. Creates a backend session
2. Automatically launches `scripts/desktop-monitor.js`
3. Streams classified events to the timeline in real time

The agent uses native OS tooling with no extra npm packages: `osascript`/`ioreg` on macOS, and PowerShell + Win32 APIs on Windows. It detects the active app, window title, and browser domain where available. By default it samples every 2 seconds, reports a window after 2 seconds of continuous stay, and refreshes long-running activity in 5-second chunks; idle time is capped at 5 minutes so stepping away doesn't inflate focus scores.

**Status indicators:**

| Status | Meaning |
|---|---|
| `Tracking` | Session active, desktop agent running |
| `Session active · agent offline` | Session exists, agent not detected |
| `Needs attention` | Desktop access, PowerShell, or platform support needs attention |
| `Off` | No active session |

> On macOS, grant Accessibility permission to the app that launched the backend — Terminal, VS Code, Cursor, etc. On Windows, make sure the backend is running in your interactive desktop session with Windows PowerShell available.

**Known monitor limits:**
- Browser domain detection is exact for macOS Chrome/Safari; Windows infers domains from visible URLs or common browser title hints, so it can be less precise
- Gemma semantic classification requires Ollama or a Google API key; without either, classification falls back to rule-based logic
- Single-user, single-machine, local use only
- The 2-second reporting threshold is low by design for testing; consider 60s+ for production

The standalone agent is also available for debugging:

```bash
npm run monitor-agent
```

Run a one-shot desktop access check without starting a monitor session:

```bash
npm run monitor-agent -- --probe
```

> Do not run both the UI-managed and standalone agents at the same time — events will be duplicated.

---

## Classification rules

Activity is matched by app name and domain:

- **Focus** — VS Code, Cursor, Xcode, Terminal, Word, Excel, Notion, Figma, GitHub, StackOverflow, …
- **Distraction** — Reddit, Instagram, TikTok, Twitter/X, Netflix, Twitch, YouTube (unless task context matches), …

Rules are editable in **Settings → Monitor Classification** and persisted in `server/data/classification.json`.

---

## API reference

The backend runs on `http://localhost:8787`.

<details>
<summary>Expand full API list</summary>

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/breakdown` | Local Gemma task breakdown with deterministic fallback |
| `POST` | `/api/replan` | Constraint-aware adaptive recovery proposal (model-backed or deterministic fallback) |
| `GET` | `/api/provider/health` | Local Gemma provider status and cloud-call counter |
| `GET` | `/api/monitor/provider/health` | Monitor inference provider status (Ollama/API/local) |
| `GET` | `/api/stats` | Daily focus stats |
| `POST` | `/api/stats/focus-session` | Record a focus session |
| `POST` | `/api/stats/completed-task` | Record a completed task |
| `POST` | `/api/stats/distraction` | Record a distraction event |
| `GET` | `/api/monitor/stream` | SSE stream for real-time events |
| `POST` | `/api/monitor/session/start` | Start a monitor session |
| `POST` | `/api/monitor/session/end` | End a monitor session |
| `GET` | `/api/monitor/session/active` | Get the active session |
| `POST` | `/api/monitor/event` | Receive a classified activity event |
| `GET` | `/api/monitor/events/:sessionId` | List events for a session |
| `GET` | `/api/monitor/agent/status` | Desktop agent status |
| `GET` | `/api/monitor/agent/probe` | One-shot desktop access check |
| `POST` | `/api/monitor/agent/start` | Start the desktop agent |
| `POST` | `/api/monitor/agent/stop` | Stop the desktop agent |
| `GET` | `/api/monitor/privacy/config` | Get privacy filter config |
| `POST` | `/api/monitor/privacy/config` | Update privacy filter config |
| `GET` | `/api/monitor/classification/config` | Get focus/distraction rules |
| `POST` | `/api/monitor/classification/config` | Update focus/distraction rules |
| `POST` | `/api/monitor/classification/config/reset` | Reset rules to defaults |

</details>

---

## Project structure

<details>
<summary>Expand project structure</summary>

```
FocusTrail/
├── scripts/
│   └── desktop-monitor.js          # macOS/Windows window monitor agent
├── server/
│   ├── index.js                    # Express entry point
│   ├── statsStore.js               # Stats helpers and computeStats()
│   ├── replan.js                  # Constraint-aware recovery proposal generation
│   └── monitor/
│       ├── routes.js               # /api/monitor endpoints
│       ├── agent.js                # Agent process lifecycle
│       ├── store.js                # Session/event persistence + crash recovery
│       ├── stream.js               # SSE broadcast
│       ├── classifier.js           # Rule-based focus/distraction classifier
│       ├── classificationConfig.js # Editable classification rules
│       ├── privacy.js              # Privacy filter
│       └── statsBridge.js          # Writes events to stats, broadcasts stats.updated
└── src/
    ├── App.jsx                     # Global state, layout, SSE stats listener
    ├── services/
    │   ├── statsApi.js             # /api/stats fetch wrappers
    │   ├── replanApi.js            # /api/replan with browser fallback
    │   └── monitorApi.js           # /api/monitor fetch wrappers + SSE
    ├── components/
    │   ├── panels/                 # Monitor, Stats, Calendar, Settings, Notes
    │   ├── views/                  # ViewA (home), ViewB (task), ViewCE (tree), FocusDetail
    │   └── common/                 # Shared UI primitives
    └── utils/
        ├── taskTree.js             # Tree traversal helpers
        ├── replan.js               # Version checking, proposals and undo records
        └── storage.js              # localStorage loaders
```

</details>

---

## Tech stack

- **Frontend** — React 19, Vite 7, Tailwind CSS, Lucide icons
- **Backend** — Node.js, Express, Server-Sent Events
- **AI** — Gemma 4 via Ollama (local, recommended) · Google AI Studio API (cloud dev fallback) · Transformers (direct, high-RAM) · deterministic rules (no-model fallback)
- **Monitor** — macOS `osascript` / `ioreg`, Windows PowerShell / Win32 APIs (no native addons)
- **Storage** — localStorage (tasks/notes), JSON files (stats/sessions)

---

## Contributing

Pull requests are welcome. For significant changes, please open an issue first to discuss what you'd like to change.

1. Fork the repo
2. Create a feature branch: `git checkout -b feat/your-feature`
3. Commit your changes: `git commit -m "feat: add your feature"`
4. Push and open a PR against `main`

---

## License

Original FocusTrail source code © 2026 **Stella (Yuxuan) Jiang**, under the [Apache License 2.0](LICENSE). Existing third-party copyright and license notices remain applicable; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Third-party models and assets retain their respective terms.
