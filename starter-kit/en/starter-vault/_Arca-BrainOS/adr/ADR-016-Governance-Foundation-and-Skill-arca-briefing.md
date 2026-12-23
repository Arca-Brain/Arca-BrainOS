---
date: "2026-12-21"
title: "ADR-016: Governance Foundation (Data & Delegation) and Skill arca-briefing"
status: "accepted"
tags:
  - adr
  - architecture
  - arca-brainos
  - governance
  - proactivity
---

# 📜 ADR-016: Governance Foundation (Data & Delegation) and Skill `arca-briefing`

---

## 1. Context & Problem Statement
With the adoption of persistent or scheduled agent orchestrators (e.g., OpenBot, Hermes, OpenClaw, CLI cron, OpenCode, Claude Code) and the shift from a purely reactive CLI cognitive OS toward useful proactivity, two structural gaps emerged:
1. **No unified Data + Delegation governance layer:** Life Areas (`3-Domaines-de-vie/`) mix sensitive domains (health, finance, private/relational notes) and standard domains (learning, creativity, travel, logistics) without declarative rules defining which engine is permitted to read a domain (ZDR vs. standard runner) or what autonomous initiative is allowed.
2. **Dormant macro-temporal signals:** Area cards already contain `## 📅 Seasonal Agenda` sections, vaults may include a key dates/birthdays register, an incubation folder (`1-Projects/_Incubation/`), and `last_session` timestamps, yet no skill proactively surfaces these signals without creating notification noise.

---

## 2. Decision

### 2.1. Hybrid Governance Foundation (`governance.md` + Write-Time YAML Keys)
1. **Canonical YAML Keys on Life Areas (`3-Domaines-de-vie/*.md` and `Template-Area.md`):**
   - `confidentiality: "standard"` *(any regular runner allowed)* or `"sovereign"` *(European Zero Data Retention engine, e.g., Scaleway Paris ZDR, or 100% local inference, e.g., Ollama, exclusively)*.
   - `proactive: true` or `false` *(allows or forbids proactive passes on the Area)*.
2. **Project Inheritance & Override Rule (`1-Projects/P-*.md`):**
   - **Explicit override first:** If a `P-` project defines `confidentiality:` (or `proactive:`) in its own frontmatter, that value takes precedence.
   - **Automatic inheritance (Strictest-Wins):** Otherwise, the project inherits from its parent Areas (`areas:`). If at least one parent Area is `sovereign`, the project resolves to `sovereign`. If at least one parent Area is `proactive: false`, the project resolves to `proactive: false`.
   - **Backward compatibility (Implicit defaults):** Any Area without `confidentiality:` defaults to `standard` (unless specified in `governance.md`); without `proactive:`, it defaults to `true`. Existing `P-` files require zero migration.
3. **Central File `_Arca-BrainOS/governance.md` (instantiated from `Template-Governance.md`):**
   - Located at the root of `_Arca-BrainOS/` alongside `memory.md`, `rules-email.md`, and `rules-tasks.md`.
   - Centralizes: the short shared delegation constitution (anti-noise golden rule, autonomy membrane), an optional pointer to an external key dates/birthdays note inside the Vault (strictly preserving [[ADR-002-Decoupled-Two-Part-Architecture-Engine-vs-Vault]]), the Area matrix with mini-mandates (*delegated / kept + reason*), and a 30-day anti-repetition log for dismissed items.

### 2.2. Standalone Skill `Skill_arca-briefing.md` (100% Pure Markdown & Orchestrator-Agnostic)
1. **Portability (ADR-001):** Dedicated macro-life radar skill, distinct from `arca-resume` (micro-project), written in 100% pure Markdown with zero external script or orchestrator lock-in.
2. **Backward-Compatible Bootstrap Mode:** If `_Arca-BrainOS/governance.md` is missing (e.g., upgrading from `v1.0.0`), the skill never fails: it offers a 1-step interactive initialization assistant based on `Template-Governance.md`.
3. **Self-Cleaning Single Airlock (Targeted Derogation to ADR-005):**
   - Target file: `0-Inbox/Brief-Arca-Semaine.md` (excluded from raw scans in `Skill_arca-inbox-process.md`, mirroring `Emails-Actions-Todo.md` from [[ADR-012-Skill-arca-task-process]]).
   - **Stage 1 (`arca-briefing`):** Silently generates or overwrites `0-Inbox/Brief-Arca-Semaine.md` (< 1 page max, silence rule for empty sections).
   - **Stage 2 (`arca-briefing review`):** Interactive review routing approved actions to `P-` projects or `0-Inbox/Emails-Actions-Todo.md`, optionally waking incubating projects, logging dismissed items for 30 days in `governance.md`, and deleting (`rm`) the brief to restore *Inbox Zero*.
4. **4 Tracked Signals:** Active seasonal rituals (+ J-15 transition alert), key dates/birthdays (J+21 rolling window via `ephemeride_source` pointer if configured), incubating projects matching the season (max 1-2), and dormant active projects (`last_session > 60 days`).
5. **Execution Safety (Sovereign ZDR vs. Safe Degraded Mode):**
   - **Full run:** Exclusively on a sovereign ZDR or local engine (CLI or scheduled agent).
   - **Safe Degraded Mode (non-ZDR runner):** Explicit warning banner at the top of the brief and mechanical exclusion of all `sovereign` Areas and Projects.

---

## 3. Consequences & Trade-offs
- **Benefits:** Clear, inherited privacy protection with zero bloat on `P-` files; 100% backward compatible (`v1.1.0` minor release); orchestrator-agnostic foundation reusable for future proactive skills (monitoring, household logistics).
- **Trade-offs:** Documented, bounded derogation to ADR-005 for the single `0-Inbox/Brief-Arca-Semaine.md` airlock; enforcement of `sovereign` relies on runner configuration and the skill's self-check protocol.

---

## 4. Alternatives Rejected
- **Merging into `arca-resume`:** Rejected to keep micro-project session framing lean.
- **Writing to `2-Ressources/IA-generated/`:** Rejected in favor of an actionable, self-cleaning Inbox Zero airlock.
- **Using `cloud` vs. `sovereign`:** Rejected as misleading (European ZDR providers are also cloud); replaced with `standard` vs. `sovereign`.
- **Moving personal dates notes inside `_Arca-BrainOS/`:** Rejected to preserve strict engine/data decoupling (ADR-002).
- **Mandatory Python date script in Stage 1:** Rejected to preserve 100% Markdown portability (ADR-001).

---

## 5. References & Links
- Skills & Templates: [[Skill_arca-briefing]], [[Skill_arca-inbox-process]], [[Template-Governance]], [[Template-Area]], [[Template-Project]], `_Arca-BrainOS/governance.md`
- Related ADRs: [[ADR-001-LLM-Agnostic-Portability-and-Sovereignty]], [[ADR-002-Decoupled-Two-Part-Architecture-Engine-vs-Vault]], [[ADR-005-Sanctuarized-AI-Zone-Partitioning]], [[ADR-012-Skill-arca-task-process]]
