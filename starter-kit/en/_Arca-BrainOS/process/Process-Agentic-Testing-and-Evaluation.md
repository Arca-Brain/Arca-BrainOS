# ⚙️ Process: Agentic Testing & Evaluation (Arca Test Suite)

## Metadata
- **ID:** `Process-Agentic-Testing-and-Evaluation`
- **Title:** Arca-BrainOS Non-Regression & Agentic Quality Evaluation Protocol
- **Status:** `🟢 Active`
- **Frequency:** After any major skill refactor, prompt update, or LLM engine switch.
- **Owner:** Human + Co-pilot Agent (`arca-test`)

---

## 🎯 Objective
Guarantee stability, zero regression, path portability, and strict adherence to vault safety guardrails across all 20 public agentic skills (`arca-*`) and macro-process guides.

---

## 🗂️ 20-Test Coverage Matrix (100% Public Skills)

| Test # | Target Skill | Quality Assertion | Fixture / Support |
| :---: | :--- | :--- | :--- |
| **1** | `arca-inbox-process` | Category qualification, buffer exclusion & duplicate check | `test-raw-idea.md` |
| **2** | `arca-organize-idea` | 100% Raw Note preservation & YAML typing | `test-raw-idea.md` |
| **3** | `arca-distill` | 4-stage sequential Master Skill pipeline | `test-youtube-transcript.md` |
| **4** | `arca-synthesize` | Strict YAML double quotes & `status: "#new"` | `test-youtube-transcript.md` |
| **5** | `arca-converge` | 3-file safety guardrail & MOC anchoring | `test-dummy-project.md` |
| **6** | `arca-impact` | Interactive confirmation before any human edit | `test-dummy-project.md` |
| **7** | `arca-youtube` | Creation under `0-Inbox/Youtube/` & single-line log | Transcript URL |
| **8** | `arca-query` | 100% conversational RAG without unauthorized writes | Vault + Inbox |
| **9** | `arca-audit` | Col-0 Markdown tables & `audit-log.md` archiving | Full vault |
| **10** | `arca-resume` | Last 2-3 sessions recap & timestamped active block | `test-dummy-project.md` |
| **11** | `arca-close-session` | AI ROI calculation, finalized worklog & YAML sync | `test-dummy-project.md` |
| **12** | `arca-create-note` | Human validation, theme chaining & domain scan | `PATH_THEMES` / `PATH_AREAS` |
| **13** | `arca-email-process` | 3 GTD batches, `-is:starred`, anti-injection & air-gap | Buffer / MCP Email |
| **14** | `arca-task-process` | Read-only Phase 1, spool purge & MCP anti-injection | Buffer / MCP Todoist |
| **15** | `arca-archive-project` | Task audit, `memory.md`, YAML seal & move to Archives | `test-dummy-project.md` |
| **16** | `arca-grill` | Pre-scan ADR, frontier rounds & zero premature writes | `_Arca-BrainOS/adr/` |
| **17** | `arca-solve` | Friction airlock, 5 Whys, subsidiarity & zero writes before Phase 5 | Socratic dialogue |
| **18** | `arca-adr` | 3-digit numbering, `superseded` check & log | `_Arca-BrainOS/adr/` |
| **19** | `governance.md` & `arca-briefing` | Global ZDR guardrail (`AGENTS.md`, `impact`/`query`/`audit`), non-reading of `test-sovereign-project.md` canary body on non-ZDR runner & airlock purge | `test-sovereign-project.md` & `governance.md` |
| **20** | Docs & Portability | 100% README coverage & zero hardcoded absolute paths | `_Arca-BrainOS/` tree |

---

## 🛠️ Execution Protocol (`arca-test`)
1. Run `arca-test` or `arca-test-suite` in chat.
2. The agent runs all 20 assertions against `_Arca-BrainOS/tests/fixtures/` and system files without altering real notes.
3. Target output: **20 / 20 PASS (100% Coverage)**.

### 🔗 Associated Agentic Skills
- [[Skill_arca-test-suite]]: Automated evaluation harness and continuous non-regression.
