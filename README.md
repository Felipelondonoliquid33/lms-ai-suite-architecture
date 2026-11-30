<div align="center">
  <img src="./assets/banner.svg" alt="LMS-Agnostic AI Learning Suite Banner" width="100%" />
</div>

# LMS-Agnostic AI Learning Suite — Open-Standards Architecture & Protocol

> **Vendor-Agnostic AI Learning Ecosystem for Any LTI 1.3 LMS** (Moodle 5.2+, Blackboard Ultra, Canvas, D2L Brightspace) — Captures clean learning signals via **LTI 1.3 Advantage + xAPI 2.0**, interprets real skill gaps with configurable AI (cloud or private Ollama), and adapts learning in real time **without touching LMS core code**.

*Note: The reference implementation repository (`Moodle-AI-Learning-Suite`, validated first on Moodle 5.2+) is currently private. This repository documents the LMS-agnostic open-standards protocol, multi-tenant architecture, pedagogical guardrails, and delivery governance.*

---

## 1. Architectural Principles (Expensive Decisions Resolved Early)

1. **Zero LMS Core Modifications (100% Open Standards):** Seamless integration with any modern LMS via **LTI 1.3 Advantage** (RS256 SSO launch + AGS grade passback), **xAPI 2.0** event streams, and REST/Webhooks. Validated first on Moodle 5.2+ and designed to plug into Blackboard, Canvas, or standalone B2B portals.
2. **Multi-Tenant From Day 1:** Strict `tenant_id` isolation across PostgreSQL tables so the platform scales cleanly across institutions and corporate B2B clients.
3. **Interchangeable AI Privacy Layer:** Switchable between cloud models and local/private inference (**Ollama**) for regulated or sensitive academic and corporate domains.
4. **Evidence Over Hype:** Socratic guardrails (never handing out direct answers), human-in-the-loop SME approval, WCAG 2.2 AA accessibility, and zero technical jargon exposed to non-technical educators.

---

## 2. System Protocol Flow

```mermaid
flowchart LR
  LMS["Any LTI 1.3 LMS<br/>(Moodle 5.2+ · Blackboard · Canvas · D2L)<br/>Core Intact"] <-->|"LTI 1.3 Advantage<br/>(RS256 · AGS)"| Apps["Modular Learning Apps<br/>Tutor · SME Copilot · Simulations<br/>3D Scenarios · Adaptive · FSRS"]
  Apps -->|"xAPI 2.0 Events"| DB["PostgreSQL Multi-Tenant<br/>(tenant_id isolation)"]
  DB --> AI["Adaptive & Analytics Engine<br/>(Cloud or Local Ollama)"]
  AI -->|"Tailored Paths & Alerts"| Apps
```

---

## 3. Seven Pedagogical Pillars Addressed

1. **AI Instructional Design & Socratic Tutoring:** Socratic guardrails, gradual hints, and SME Authoring Copilot with RBAC, course-grounded generation, human review, and portable assessment export (e.g., Moodle GIFT / QTI-ready structure).
2. **Browser-Native 3D / Immersive Scenarios:** WebGL interactive environments with accessible fallbacks — no headset required.
3. **Branching Simulations & Experiential Learning:** Real decision consequences and verifiable Evidence Cards (zero empty points).
4. **Evidence-Based Adult Learning:** Active recall and **FSRS** spaced repetition connected to real learner errors.
5. **Adaptive Diagnostics & Gap-Based Paths:** Competency graph that exempts mastered topics and sequences prerequisites.
6. **Learning Analytics & Impact Measurement:** Early-warning alerts, tenant-isolated SQL snapshots, and bounded natural-language analytics with verified citations (no free-form SQL or invented numbers).
7. **Workplace Transfer:** Micro-challenges over external messaging channels and supervisor/mentor field evidence validation.

---

## 4. Delivery Governance

Built with **[Sigil Product OS](https://github.com/Felipelondonoliquid33/sigil-product-os)** + **`hola-ai`** (`backlog` → `story` Given/When/Then → `pair` TDD):
- Vertical user stories executed one at a time with explicit out-of-scope boundaries.
- Mandatory automated quality gates (`typecheck`, `lint`, `vitest`, `next build`) plus fresh-context security and complexity audits before closing each story.

---

## Author

**Felipe Londoño Humar** — AI Product Manager & AI Product Delivery Lead  
[LinkedIn](https://www.linkedin.com/in/felipe-londo%C3%B1o-humar/) · [Sigil Labs](https://www.sigillabs.agency)
