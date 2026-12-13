# 🧠 ConceptGraph AI — Root-Cause Learning & Misconception Mapper

> **Built for Edvinci AI Hackathon 2026 (Theme: AI in Education)**  
> *Don't just summarize — find the exact missing prerequisite holding a student back.*

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-38bdf8?style=for-the-badge)](https://<your-username>.github.io/ConceptGraph-AI/)
[![License](https://img.shields.io/badge/License-MIT-10b981?style=for-the-badge)](#license)

---

## 🎯 The Problem
When students struggle with a complex topic—like **Ohm's Law**, **Recursion**, or **DNA Transcription**—standard AI chatbots simply dump a long wall of summary text or give away the final answer. In reality, most learning roadblocks happen because of an **unnoticed gap in an earlier prerequisite concept** or a **hidden misconception**.

## 💡 The Solution
**ConceptGraph AI** transforms any STEM, biology, or programming topic into an **interactive 4-stage prerequisite dependency graph**:

1. **Foundation 1 (Core Quantity / Definition):** Tests baseline intuition and units.
2. **Foundation 2 (Mechanism / Scaling):** Checks cause-and-effect relationships.
3. **Target Concept (Synthesis):** Evaluates multi-step applied reasoning.
4. **Misconception Trap ⚠️:** Targets the single most common cognitive trap students fall into.

Each node features a **30-second diagnostic micro-challenge**. Wrong answers mark the node as a **Root-Cause Gap** and generate a targeted remediation plan, while right answers unlock **Mastery** status.

---

## ✨ Key Features
- **Interactive Prerequisite Dependency Tree:** Visual progression from foundational concepts to synthesis and common traps.
- **Root-Cause Misconception Diagnosis:** Automatically pinpoints the earliest broken foundation node instead of treating symptoms.
- **Zero-Setup Instant Demo Mode:** Includes 4 pre-built deep interactive graphs (*Ohm's Law & Circuits*, *DNA Transcription & Mutations*, *Recursion & Call Stack*, *Newton's Second Law*) that work offline with zero API keys.
- **Live LLM API Mode:** Bring any OpenAI-compatible API key (OpenRouter, Groq, etc.) to dynamically generate custom prerequisite graphs for any topic on the fly.
- **Zero-Dependency Architecture:** Built as a single, ultra-fast HTML/CSS/JS application (~560 lines) that runs smoothly on low-RAM mobile browsers and deploys anywhere in seconds.

---

## 🚀 Quick Start & Deployment

### Run Locally
```bash
git clone [https://github.com/](https://github.com/)<your-username>/ConceptGraph-AI.git
cd ConceptGraph-AI
# Open index.html directly in any browser, or serve locally:
python3 -m http.server 8080

