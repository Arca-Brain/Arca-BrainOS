# 📜 Architecture Decision Records (ADR - Arca-BrainOS)

> *This directory hosts all Architectural Decision Records for Arca-BrainOS following the standard template [[Template-ADR]].*
> *Each decision seals a structural architectural choice to guarantee long-term system stability and prevent future regressions.*

---

### 🏛️ Foundational v1.0.0 Architecture (Retro-Documented)

1. [[ADR-001-LLM-Agnostic-Portability-and-Sovereignty]] : *Absolute portability and LLM-agnostic sovereignty (from sovereign cloud to 100% private local via Ollama).*
2. [[ADR-002-Decoupled-Two-Part-Architecture-Engine-vs-Vault]] : *Strict 2-part decoupled architecture (`_Arca-BrainOS/` engine vs sovereign user vault).*
3. [[ADR-003-Write-Time-Decoupled-PARA-Ontology]] : *Relational write-time PARA ontology (`P-`, `T-`, `Area`) vs rigid hierarchical folders and naive RAG.*
4. [[ADR-004-GTD-Incubation-and-Focus-Preservation]] : *GTD incubation airlock (`1-Projects/_Incubation/`, `status: someday`) protecting active focus.*
5. [[ADR-005-Sanctuarized-AI-Zone-Partitioning]] : *Sanctuarization of AI writing zone (`2-Ressources/IA-generated/`) and inviolability of human notes.*
6. [[ADR-006-Four-Stage-Decoupled-Distillation-Pipeline]] : *Modular 4-stage distillation pipeline (`arca-distill`) connecting raw monitoring to project action.*
7. [[ADR-007-Dichotomy-Intellectual-vs-Real-World-Projects]] : *Separate qualification of intellectual projects (`themes: [...]`) and physical real-world projects (`themes: []`).*
8. [[ADR-008-Deep-Work-Protocol-and-Time-ROI-Audit]] : *Ritualized session framing (`arca-resume`, `arca-close-session`) and mathematical time-saved measurement.*
9. [[ADR-009-Four-Layer-Frugal-CoALA-Memory-Model]] : *Layered 4-tier frugal textual memory architecture (`_Arca-BrainOS/memory.md` < 50 lines).*

---

### 🚀 Post-v1.0.0 Extensions

10. [[ADR-010-Skill-arca-email-process]] : *Hybrid messaging gateway (MCP/local), GTD action extraction, and supervised inbox management without raw body storage.*
11. [[ADR-011-Single-MIT-Open-Source-License]] : *Adoption of a single universal MIT open-source license across the entire repository.*
12. [[ADR-012-Skill-arca-task-process]] : *GTD task orchestration (Single Unified Dashboard), self-cleaning dispatch of `Emails-Actions-Todo.md` to Todoist via MCP (`@doist/todoist-mcp`), and sidecar memory `rules-tasks.md`.*
15. [[ADR-015-Skill-arca-solve-and-5-Whys-Root-Cause-Analysis]] : *Standalone problem-solving and root-cause analysis skill (`arca-solve`), 5 Whys causal deconstruction (Toyota / Qonto), friction quantification airlock, conditional emotional scan, and strict subsidiarity ladder.* *(Note: numbers 013-014 are reserved for private vault-only extensions.)*
16. [[ADR-016-Governance-Foundation-and-Skill-arca-briefing]] : *Hybrid governance foundation (`_Arca-BrainOS/governance.md` + `confidentiality: standard|sovereign` & `proactive: true|false` YAML keys with project inheritance), and standalone `arca-briefing` skill (self-cleaning `0-Inbox/Brief-Arca-Semaine.md` airlock, sovereign ZDR vs. safe degraded mode).*
