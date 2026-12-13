# 🧠 ConceptGraph AI — Root-Cause Learning & Misconception Mapper

> **Built for Edvinci AI Hackathon 2026 (Theme: AI in Education)**
> *Don't just summarize — find the exact missing prerequisite holding a student back.*
> 🔴 **Live App:** [https://conceptgraph-ai.vercel.app](https://conceptgraph-ai.vercel.app)

[![License](https://img.shields.io/badge/License-MIT-10b981?style=for-the-badge)](#license)
[![Vercel](https://img.shields.io/badge/Deploy-Vercel-0284c7?style=for-the-badge)](#deployment)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-0-38bdf8?style=for-the-badge)](#tech-stack)

---

## 🎯 The Problem
When students struggle with a complex topic — like **Ohm's Law**, **Recursion**, **CRISPR-Cas9**, or **VSEPR geometry** — standard AI chatbots dump a wall of summary text or hand over the final answer. In reality, most learning roadblocks come from an **unnoticed gap in an earlier prerequisite** or a **hidden misconception**, not from a lack of explanation.

## 💡 The Solution
**ConceptGraph AI** turns any STEM, biology, or programming topic into an interactive **4-stage prerequisite dependency graph**:

1. **Foundation 1 (Core Concept):** Tests baseline intuition, definitions, and units.
2. **Foundation 2 (Mechanism / Scaling):** Checks cause-and-effect relationships.
3. **Target Concept (Synthesis):** Evaluates multi-step applied reasoning.
4. **Misconception Trap ⚠️:** Targets the single most common cognitive trap.

Each node carries a **30-second diagnostic micro-challenge**. Wrong answers flag the node as a **Root-Cause Gap** and generate a targeted remediation plan; correct answers unlock **Mastery** status. A diagnosis banner pinpoints the *earliest broken foundation*, so students fix the real blocker instead of the symptom.

---

## 🏗️ Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                         USER  (Browser)                           │
│          Single-file index.html  •  Zero dependencies  •  Edge    │
└───────────────┬──────────────────────────────────┬───────────────┘
                │                                   │
        ┌───────▼─────────┐                ┌────────▼──────────┐
        │  PRESETS  (6)   │                │  Live AI Drawer   │
        │  Offline graphs │                │ Groq / OpenAI-    │
        │  ohms·dna·rec·  │                │ compatible fetch  │
        │  newton·crispr· │                │ (sub-second LLM)  │
        │  bonding        │                └────────┬──────────┘
        └───────┬─────────┘                         │ HTTPS POST
                │                                   │
                ▼                                   ▼
        ┌────────────────────────────────────────────────────────┐
        │  Engine:  parse → validate (4 nodes) → render graph     │
        │  • Prerequisite dependency flow                          │
        │  • 30s MCQ micro-challenges                            │
        │  • Root-cause diagnosis (earliest gap)                  │
        │  • Mastered / Gap status → Download Study Plan (.md)    │
        └───────────────────────────────┬────────────────────────┘
                                        │
                                        ▼
        ┌────────────────────────────────────────────────────────┐
        │   Vercel Edge  →  https://conceptgraph-ai.vercel.app    │
        └────────────────────────────────────────────────────────┘
```

**Request / response flow (live mode):**
`Topic input → OpenAI-compatible fetch (Groq llama-3.3-70b-versatile) → regex JSON extract → schema validation (4 nodes, options[4], answer 0–3) → render → diagnose → export .md`

---

## ✨ Key Features
- **Interactive Prerequisite Dependency Tree:** Visual progression from foundational concepts to synthesis and common traps, with live "feeds into" connectors.
- **Root-Cause Misconception Diagnosis:** Automatically isolates the *earliest* broken foundation node instead of treating symptoms, and recommends a fix.
- **Six High-Rigor Offline Presets (no API key needed):** *Ohm's Law & Circuits*, *DNA Transcription & Mutations*, *Recursion & Call Stack*, *Newton's Second Law*, **CRISPR-Cas9 Gene Editing**, and **Chemical Bonding & VSEPR Geometry**.
- **Live LLM Mode (sub-second Groq):** Bring any OpenAI-compatible key (default Groq `llama-3.3-70b-versatile`) to generate custom graphs for *any* topic on the fly.
- **Downloadable Study Plan (.md):** One click exports the current topic's **Mastered vs. Gap Detected** nodes, explanations, and remediation steps as Markdown.
- **Bulletproof Parsing:** Safe regex JSON extraction (`/\{[\s\S]*\}/`) plus strict schema validation — API errors surface the exact `json.error.message` instead of crashing with `Cannot read properties of undefined`.
- **Zero-Dependency Edge Architecture:** A single ~940-line vanilla HTML/CSS/JS file (~37 KB) that runs smoothly on low-RAM mobile browsers and deploys anywhere in seconds.

---

## 🔬 How a Diagnostic Works
1. A topic is mapped into a 4-node chain (Foundation 1 → Foundation 2 → Target → Trap).
2. The learner clicks a node and answers its 30-second MCQ.
3. **Correct** → node marked ✅ *Mastered*; **Wrong** → node marked ❌ *Gap Detected* with root-cause explanation + remediation.
4. The banner surfaces the **first** gap, so study time is spent where it matters most.
5. When ready, **📥 Study Plan (.md)** downloads a revision sheet split into Mastered and Priority-Fix sections.

---

## 🧪 The Six Built-In Presets
| Preset | Foundation 1 | Foundation 2 | Target Concept | Misconception Trap |
|--------|--------------|--------------|----------------|--------------------|
| Ohm's Law & Circuits | Voltage | Resistance scaling | Parallel branches | "R depends on V" |
| DNA Transcription | Base pairing | Codons | Frameshift vs. substitution | Template vs. coding strand |
| Recursion | Base case | Converging subproblems | Call-stack unwinding | Print order |
| Newton's Second Law | Net force | F = ma | Connected systems | Zero net force ≠ zero velocity |
| **CRISPR-Cas9** | Guide RNA & PAM | Cas9 double-strand break | NHEJ vs. HDR | Off-target cleavage |
| **Chemical Bonding** | Valence / octet | Covalent vs. coordinate | sp³ / sp² shapes | Lone-pair angle shrink |

---

## 🛠️ Tech Stack
- **Frontend:** Vanilla HTML5 + CSS3 + ES6+ JavaScript (single file, **zero npm dependencies**).
- **AI Engine:** Client-side `fetch` to an OpenAI-compatible endpoint. Default **Groq** `https://api.groq.com/openai/v1/chat/completions` with model `llama-3.3-70b-versatile`.
- **Fallback:** Six fully offline presets + a dynamic template — works with **no key and no network**.
- **Hosting:** Vercel (static, edge-served, global).

---

## 🚀 Quick Start & Deployment

### Run Locally
```bash
git clone https://github.com/<your-username>/ConceptGraph-AI.git
cd ConceptGraph-AI
# Open index.html directly in any browser, or serve locally:
python3 -m http.server 8080
# then visit http://localhost:8080
```

### Connect Live AI (Optional)
1. Click **⚙️ Live AI Key** in the app header.
2. The drawer defaults to Groq's endpoint and `llama-3.3-70b-versatile`.
3. Paste your Groq (or any OpenAI-compatible) API key — stored only in browser RAM, never persisted.
4. Type any topic and hit **Generate Concept Graph ⚡**.

### Deploy to Vercel
```bash
# Option A — Vercel CLI
npm i -g vercel
vercel

# Option B — Git integration
# 1. Push this repo to GitHub.
# 2. In Vercel, "Import Project" → select the repo.
# 3. Framework Preset: "Other" · Build Command: (none) · Output: ./  (serves index.html)
# 4. Deploy. Live URL: https://conceptgraph-ai.vercel.app
```
No build step, no environment variables, no backend required.

---

## 📝 Edvinci 2026 Hackathon Submission Summary
**ConceptGraph AI** is a zero-dependency, single-file web app that rethinks how students learn hard STEM and biology topics. Instead of dumping summary text, it builds an interactive 4-stage prerequisite dependency graph — Foundation 1, Foundation 2, Target Concept, and a Misconception Trap — and challenges learners with 30-second diagnostic micro-quizzes at each node. Wrong answers are flagged as Root-Cause Gaps and trigger targeted remediation, while correct answers unlock Mastery. A built-in diagnosis banner pinpoints the earliest broken foundation so students fix the real blocker, not the symptom. Powered by Groq's `llama-3.3-70b-versatile` via a client-side OpenAI-compatible fetch (with six fully offline presets as fallback), inference is sub-second and runs entirely on the edge with no backend or build step. The result is fast, private, and deployable anywhere in seconds — ideal for equitable, on-device learning.

---

## ✅ QA Verification Checklist
- [x] All **6 presets** (ohms, dna, recursion, newton, crispr, bonding) load with strict schema parity (`stage`, `title`, `sub`, `summary`, `question`, `options`[4], `answer`[0–3], `explanation`, `remediation`).
- [x] **Reset Graph** button clears all Mastery/Gap state without errors.
- [x] **📥 Study Plan (.md)** download builds and saves a Markdown file (Mastered + Gap sections) for the active topic.
- [x] **Custom Groq generation** hardened: `res.ok` / `choices` guard, exact `json.error.message` thrown, safe regex JSON extract, and 4-node + answer-index validation.
- [x] No `Cannot read properties of undefined` on malformed/empty API responses.
- [x] **Mobile (360px)** audit: added `@media (max-width: 480px)` rules (full-width search/buttons, single-column grid, wrapped header actions, `overflow-x: hidden`, `overflow-wrap: break-word`) — no horizontal overflow or clipped inputs.
- [x] **Desktop** audit: two-column workspace above 880px, sticky blurred header, no broken event listeners.
- [x] Default Endpoint URL = `https://api.groq.com/openai/v1/chat/completions`, default Model ID = `llama-3.3-70b-versatile`.
- [x] Full script executes end-to-end under a mock DOM (boot `loadPreset("ohms")`) with no runtime errors; `node --check` passes.

---

## 📄 License
MIT — see [LICENSE](LICENSE).
