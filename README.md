# Moodle AI Learning Suite — Product & Architecture Showcase

> **Modular AI Learning Ecosystem for Moodle 5.2+** — Captures clean learning signals via **LTI 1.3 Advantage + xAPI 2.0**, interprets real skill gaps with configurable AI (cloud or private Ollama), and adapts learning in real time **without touching Moodle core**.

*Note: The implementation repository (`Moodle-AI-Learning-Suite`) is currently private. This repository documents the product vision, open-standards architecture, pedagogical guardrails, and delivery methodology.*

---

## 1. Architectural Principles (Expensive Decisions Resolved Early)

1. **Zero Moodle Core Changes:** 100% standards-based integration via **LTI 1.3 Advantage** (seamless launch + AGS grade passback), **xAPI 2.0**, and REST/Webhooks.
2. **Multi-Tenant From Day 1:** `tenant_id` isolation across PostgreSQL tables so the suite validates first on Moodle 5.2+ and scales cleanly to B2B organizations.
3. **Interchangeable AI Privacy Layer:** switchable between cloud models and local/private inference (**Ollama**) for sensitive corporate or academic domains.
4. **Evidence Over Hype:** Socratic guardrails (never handing out direct answers), human-in-the-loop SME approval, WCAG 2.2 AA accessibility, and zero technical jargon exposed to non-technical educators.

---

## 2. System Flow

```mermaid
flowchart LR
  Moodle["Moodle 5.2+<br/>(Core Intact)"] <-->|"LTI 1.3 Advantage<br/>(RS256 · AGS)"| Apps["Modular Learning Apps<br/>Tutor · SME Copilot · Simulations<br/>3D Scenarios · Adaptive · FSRS"]
  Apps -->|"xAPI 2.0 Events"| DB["PostgreSQL Multi-Tenant<br/>(tenant_id isolation)"]
  DB --> AI["Adaptive & Analytics Engine<br/>(Cloud or Local Ollama)"]
  AI -->|"Tailored Paths & Alerts"| Apps
```

---

## 3. Seven Pedagogical Pillars Addressed

1. **AI Instructional Design & Socratic Tutoring:** Socratic guardrails, gradual hints, and SME Authoring Copilot with RBAC, course-grounded generation, human review, and safe **Moodle GIFT** export.
2. **Browser-Native 3D / Immersive Scenarios:** WebGL interactive environments with accessible fallbacks — no headset required.
3. **Branching Simulations & Experiential Learning:** Real decision consequences and verifiable Evidence Cards (zero empty points).
4. **Evidence-Based Adult Learning:** Active recall and **FSRS** spaced repetition connected to real errors.
5. **Adaptive Diagnostics & Gap-Based Paths:** Competency graph that exempts mastered topics and sequences prerequisites.
6. **Learning Analytics & Impact Measurement:** Early-warning alerts, tenant-isolated SQL snapshots, and bounded natural-language analytics with verified citations (no free-form SQL or invented numbers).
7. **Workplace Transfer:** Micro-challenges and supervisor/mentor field evidence validation.

---

## 4. Delivery Governance

Built with **[Sigil Product OS](https://github.com/Felipelondonoliquid33/sigil-product-os)** + **`hola-ai`** (`backlog` → `story` Given/When/Then → `pair` TDD):
- Vertical user stories executed one at a time with explicit out-of-scope boundaries.
- Mandatory automated quality gates (`typecheck`, `lint`, `vitest`, `next build`) plus fresh-context security and complexity audits before closing each story.

---

## Author

**Felipe Londoño Humar** — AI Product Manager & AI Product Delivery Lead  
[LinkedIn](https://www.linkedin.com/in/felipe-londo%C3%B1o-humar/) · [Sigil Labs](https://www.sigillabs.agency)
