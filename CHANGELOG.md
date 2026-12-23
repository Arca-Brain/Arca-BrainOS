# Changelog

All notable changes to **Arca-BrainOS** are documented in this file.
This project adheres to [Semantic Versioning](https://semver.org/).

---

## [1.1.0] - 2026-12-23

### Added
- **Unified Governance Layer (`ADR-016`, FR & EN):**
  - `_Arca-BrainOS/governance.md` & `Template-Governance.md`: short delegation constitution (5 anti-noise rules), Area privacy & delegation matrix, optional `ephemeride_source` pointer, and 30-day anti-repetition registry.
  - Canonical YAML keys on Life Areas (`Template-Area.md`): `confidentiality: "standard" | "sovereign"` and `proactive: true | false`.
  - Automatic strictest-wins inheritance for projects (`1-Projects/P-*.md`) with optional explicit YAML override documented in `Template-Projet.md` / `Template-Project.md`.
- **Proactive Macro-Life Radar Skill (`Skill_arca-briefing.md`, FR & EN):**
  - 100% pure Markdown, orchestrator-agnostic (CLI, OpenBot, Hermes, OpenClaw, cron).
  - Stage 1 (`arca-briefing`): silently surfaces seasonal Area rituals (+ J-15 transitions), J+21 key dates, timely `_Incubation/` projects, and dormant active projects (> 60 days) into a single airlock `0-Inbox/Brief-Arca-Semaine.md`.
  - Stage 2 (`arca-briefing review`): interactive review routing approved actions and purging (`rm`) the airlock to restore *Inbox Zero*.
  - Built-in **Safe Degraded Mode** (mechanically excludes `sovereign` areas/projects on non-ZDR runners) and **Bootstrap Mode** for smooth upgrades from `v1.0.0`.
- **Root-Cause Problem Solving Skill (`Skill_arca-solve.md`, `ADR-015`, `Template-Resolution-Probleme.md` / `Template-Problem-Resolution.md`, FR & EN):**
  - Socratic anti-complexity sparring partner: friction quantification airlock (< 15 min/month early abandonment), dynamic 5 Whys causal deconstruction, conditional emotional scan, and strict 4-level subsidiarity ladder ("3-euro hook" before any software/AI).
- **Public Infrastructure & Sovereignty Guide (`ARCHITECTURE.md` & `ARCHITECTURE.fr.md`):**
  - 4-stage Usage-to-Infrastructure progression (Local Laptop -> Local ZDR Sovereignty -> 24/7 Mobility -> Governed Proactive AI Agents), concrete personal evolution example, and governance overview, linked directly from `README` and `MANIFESTO`.
- **Test Bench Upgrade (`Skill_arca-test-suite.md`, FR & EN):**
  - Expanded to **20 / 20** public skill coverage including `arca-solve`, `arca-briefing`, and documentation/portability checks.

### Changed
- `Skill_arca-inbox-process.md` (FR & EN): excludes `0-Inbox/Brief-Arca-Semaine.md` from raw Inbox scans alongside `Emails-Actions-Todo.md`.
- `Process-Pilotage-de-Projets-et-Deep-Work.md` / `Process-Project-Management-and-Deep-Work.md`: integrates `arca-briefing` as optional Stage 0 macro-life radar.

### Upgrading from `v1.0.0` (Zero Breaking Changes)
- `v1.1.0` is **100% backward compatible** with existing `v1.0.0` vaults.
- Existing Areas without `confidentiality` or `proactive` YAML keys automatically default to `standard` and `true`; existing `P-` projects require zero edits.
- Copy the updated `_Arca-BrainOS/` engine files and run `arca-briefing` once: its built-in **Bootstrap Mode** will detect the missing `governance.md`, scan your existing Areas, and guide your initial setup in one step.

---

## [1.0.0] - 2026-09-12

### Added
- Official v1.0.0 open-source bilingual release (FR & EN) under the MIT License (`ADR-011`).
- Decoupled 2-part architecture (`_Arca-BrainOS/` vs. user vault), starter-kits FR/EN, 18 foundational skills including GTD email (`ADR-010`) and Todoist MCP task orchestration (`ADR-012`), `MANIFESTO`, `INSTALL`, `GETTING_STARTED`, and `CONTRIBUTING`.
