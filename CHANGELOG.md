# Changelog

All notable changes to **Arca-BrainOS** are documented in this file.
This project adheres to [Semantic Versioning](https://semver.org/).

---

## [1.1.1] - 2026-12-23

### Security & Governance Hardening (Global ZDR Enforcement)
Extends `_Arca-BrainOS/governance.md` from a `arca-briefing`-scoped rule to a **vault-wide constitutional guardrail** across all skills, harnesses, and global searches:

- **Global Harness Rule (`AGENTS.md`, FR & EN):** Added a mandatory ZDR Privacy Guardrail (Rule 6 FR / Rule 4 EN) requiring any non-ZDR runner to consult `_Arca-BrainOS/governance.md` before cross-vault scans and never read the body of `confidentiality: "sovereign"` Areas, inherited `P-` projects, or `sovereign` pointers (`ephemeride_source`).
- **Cross-Vault Skill Filters (`Skill_arca-impact.md`, `Skill_arca-query.md`, `Skill_arca-audit.md`, FR & EN):**
  - `arca-impact`: inspects only YAML frontmatter (`areas:`, `confidentiality:`) before opening any `P-*.md` and skips `sovereign` projects on non-ZDR runners.
  - `arca-query`: explicitly excludes `sovereign` Areas, inherited projects, and `ephemeride_source` from semantic and `grep` searches on non-ZDR runners.
  - `arca-audit`: excludes `sovereign` bodies from content scans and reads strictly YAML timing metadata during Step 5 ROI rollups on non-ZDR runners.
- **Canary Non-Regression Test (`Skill_arca-test-suite.md`, `Process-Test-*`, `tests/fixtures/test-sovereign-project.md`, FR & EN):** Added a dummy `sovereign` canary fixture verifying that non-ZDR runners stop at YAML frontmatter and never expose the body.

---

## [1.1.0] - 2026-12-23

### Major Highlight: Unified Governance Layer for Multi-Tier Infrastructure (Local, Sovereign ZDR, 24/7 & Proactive)
As Arca-BrainOS scales across execution setups (from a local laptop to European Zero Data Retention inference, 24/7 self-hosted agents, and scheduled proactive routines), `v1.1.0` introduces a declarative **Data & Agentic Governance Layer** so your Markdown vault stays strictly decoupled from the underlying infrastructure:

- **Infrastructure & Deployment Progression Guide (`ARCHITECTURE.md` & `ARCHITECTURE.fr.md`):** Documents the 4-stage deployment model (1. Local Laptop, 2. Sovereign & ZDR outside the US Cloud Act, 3. 24/7 Mobile & Self-Hosted, 4. Governed Proactive AI Agents), with a concrete personal evolution example and direct navigation from `README` and `MANIFESTO`.
- **Unified Governance File (`_Arca-BrainOS/governance.md`, `Template-Governance.md`, `ADR-016`, FR & EN):** Defines a concise delegation constitution (5 anti-noise rules: no unsolicited requests, no external actions without approval, no unrequested project tasks, silence rule, and 30-day anti-repetition TTL registry), a per-Area privacy & delegation matrix, and an optional `ephemeride_source` pointer.
- **Privacy Routing & Automatic Inheritance (`Template-Area.md`, `Template-Projet.md` / `Template-Project.md`):** Adds `confidentiality: "standard" | "sovereign"` and `proactive: true | false` YAML keys to Life Areas. Projects (`1-Projects/P-*.md`) inherit the strictest parent Area level automatically (with optional explicit override), enabling mechanical **Safe Degraded Mode** on non-ZDR runners.

### Additional Changes
- **New Skill `arca-briefing` (`Skill_arca-briefing.md`, FR & EN):** Orchestrator-agnostic proactive macro-life radar (CLI, OpenBot, Hermes, OpenClaw, cron). Runs in two stages: silent capture into a single `0-Inbox/Brief-Arca-Semaine.md` airlock (seasonal Area rituals, J+21 key dates, `_Incubation/` awakening, dormant projects > 60 days) followed by interactive `arca-briefing review` with auto-purge (*Inbox Zero*). Includes built-in **Safe Degraded Mode** and **Bootstrap Mode**.
- **New Skill `arca-solve` (`Skill_arca-solve.md`, `ADR-015`, `Template-Resolution-Probleme.md` / `Template-Problem-Resolution.md`, FR & EN):** Socratic anti-complexity sparring partner combining friction quantification (< 15 min/month early exit), dynamic 5 Whys causal analysis, conditional emotional scan, and a 4-level minimum subsidiarity ladder ("3-euro hook" before any software or AI).
- **Test Suite Upgrade (`Skill_arca-test-suite.md`, FR & EN):** Expanded to **20 / 20** public skill coverage including `arca-solve`, `arca-briefing`, and documentation/portability checks.
- **Workflow & Engine Alignment (FR & EN + Starter Vaults):**
  - `Skill_arca-inbox-process.md`: excludes `0-Inbox/Brief-Arca-Semaine.md` from raw Inbox scans alongside `Emails-Actions-Todo.md`.
  - `Process-Pilotage-de-Projets-et-Deep-Work.md` / `Process-Project-Management-and-Deep-Work.md`: integrates `arca-briefing` as optional Stage 0 macro-life radar.
  - Demo Life Areas (`Creativite.md`, `Travail.md`, `Creativity.md`, `Work.md`) updated with default governance YAML keys across both starter vaults.

### Upgrading from `v1.0.0` (Zero Breaking Changes)
- **100% backward compatible** with existing `v1.0.0` vaults.
- Areas without explicit `confidentiality` or `proactive` keys automatically default to `standard` and `true`; existing `P-` projects require zero edits.
- Copy the updated `_Arca-BrainOS/` folder and run `arca-briefing` once: **Bootstrap Mode** automatically detects the missing `governance.md`, scans your existing Areas, and guides initial setup in one step.

---

## [1.0.0] - 2026-09-12

### Added
- Official v1.0.0 open-source bilingual release (FR & EN) under the MIT License (`ADR-011`).
- Decoupled 2-part architecture (`_Arca-BrainOS/` vs. user vault), starter-kits FR/EN, 18 foundational skills including GTD email (`ADR-010`) and Todoist MCP task orchestration (`ADR-012`), `MANIFESTO`, `INSTALL`, `GETTING_STARTED`, and `CONTRIBUTING`.
