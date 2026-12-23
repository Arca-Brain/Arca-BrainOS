# 🛠️ Skill: arca-briefing (Proactive Seasonal, Key Dates & Project Radar)

- **Reference Process:** [[Process-Project-Management-and-Deep-Work]]
- **Reference ADR:** [[ADR-016-Governance-Foundation-and-Skill-arca-briefing]]
- **Governance File:** `_Arca-BrainOS/governance.md` *(neutral template: `_Arca-BrainOS/templates/Template-Governance.md`)*

## Trigger
Execute when the user (or a scheduled orchestrator, e.g., OpenBot, Hermes, OpenClaw, CLI cron) invokes:
- **Stage 1 (Silent Generation):** `arca-briefing` (or `briefing` / `brain-briefing`) -> generates or refreshes `0-Inbox/Brief-Arca-Semaine.md`.
- **Stage 2 (Interactive Review & Inbox Zero):** `arca-briefing review` (or *"run my review"*) -> walks through the brief with the user, routes approved actions, records dismissals, and deletes the brief.

## Objective
Provide a frugal macro-temporal radar (< 1 page) surfacing seasonal Area rituals, upcoming key dates/birthdays (J+21), timely incubating projects, and dormant active projects (> 60 days), while strictly enforcing confidentiality boundaries (`standard` vs. `sovereign`) and creating zero noise or unapproved tasks.

---

## 🌱 Bootstrap Mode & Backward Compatibility (`v1.0` ➔ `v1.1+`)

1. **Missing `_Arca-BrainOS/governance.md`:**
   - In interactive mode: never fail. Offer to initialize the governance layer by scanning `3-Domaines-de-vie/*.md`, creating `_Arca-BrainOS/governance.md` from `_Arca-BrainOS/templates/Template-Governance.md`, and optionally adding `confidentiality` and `proactive` YAML keys to existing Areas upon approval.
   - In autonomous non-supervised mode: fall back to safe minimal read-only mode and note at the top of the brief that interactive initialization is recommended.
2. **Implicit Defaults (Zero Breaking Changes):**
   - Any Area missing `confidentiality:` defaults to `standard` (unless marked `sovereign` in `governance.md`).
   - Any Area missing `proactive:` defaults to `true` (unless excluded in `governance.md`).
   - Any `P-` project missing these keys inherits automatically from its parent `areas:`.

---

## 🛡️ Privacy Protocol & Resolution (Mandatory Before Any Read)

1. **Load `_Arca-BrainOS/governance.md`** and identify the current execution engine:
   - **Sovereign ZDR Mode (Full):** Running on a sovereign Zero Data Retention provider (e.g., Scaleway Paris ZDR) or 100% local inference (e.g., Ollama) -> all Areas and Projects resolved as `proactive: true` are readable (`standard` + `sovereign`).
   - **Safe Degraded Mode (Non-ZDR Runner):** All Areas, key-date registers, and Projects resolved as `confidentiality: "sovereign"` are **strictly excluded**. Prepend an explicit warning banner:
     > `[!warning] 🛡️ Safe Degraded Mode (Non-ZDR Runner): Areas and projects marked sovereign were excluded. Run arca-briefing on a sovereign ZDR or local engine for the full brief.`
2. **Project Inheritance Rule (`1-Projects/P-*.md` & `_Incubation/`):**
   - Explicit `confidentiality:` or `proactive:` in the project frontmatter wins.
   - Otherwise, inherit the **strictest** level among parent `areas:` (`sovereign` overrides `standard`; `proactive: false` overrides `true`).
   - Orphan projects without `areas:` default to `standard`.
3. **Sanctuarization:** Any Area or Project resolved as `proactive: false` is never included.

---

## Stage 1 Workflow: Silent Generation (`arca-briefing`)

1. **Timestamp & Anti-Repetition Filter:**
   - Read current system date (`YYYY-MM-DD`, weekday, ISO week).
   - Read Section 4 (`Anti-Repetition Registry`) of `_Arca-BrainOS/governance.md` and skip any item whose ignore-until date is today or later. **Single source of truth:** rely solely on Section 4 of `governance.md`; never infer dismissed items from `_Arca-BrainOS/log.md`.
2. **Collect the 4 Signals (100% Pure Markdown, Read-Only):**
   - **Signal 1: Active Seasonality & Transitions (J-15):** Scan authorized `3-Domaines-de-vie/*.md` (`## 📅 Seasonal Agenda`) for current-month rituals, explicit near-term dates, and J-15 season transitions.
   - **Signal 2: Key Dates & Birthdays (J+21):** Check `ephemeride_source` in `governance.md` (respecting parent Area confidentiality; omit if unset) and surface events within the next 21 days with exact countdown (`D-X`).
   - **Signal 3: Incubating Projects (`1-Projects/_Incubation/`):** Surface at most 1 to 2 authorized incubating projects resonating with the current season or an explicit review date.
   - **Signal 4: Dormant Active Projects (`last_session > 60 days`):** Check authorized `1-Projects/P-*.md` frontmatters; if `last_session` is over 60 days old (and not silenced in `governance.md`), gently ask whether to keep active, move to `_Incubation/`, or archive.
3. **Write Single Airlock `0-Inbox/Brief-Arca-Semaine.md`:**
   - Write or cleanly overwrite `0-Inbox/Brief-Arca-Semaine.md` (< 1 page max, ~30-45 useful lines, no em-dashes).
   - **Silence Rule:** Omit any empty section. If all 4 signals are empty, write *"Nothing new to report this week."*
   - Log a single line in `_Arca-BrainOS/log.md`:
     `[YYYY-MM-DD HH:mm] - AI Action (Briefing): Generated [[Brief-Arca-Semaine]] (Mode: sovereign-zdr|degraded)`

---

## Stage 2 Workflow: Interactive Review & Inbox Zero (`arca-briefing review`)

1. **Numbered Presentation & Human Air-Gap:**
   - Read `0-Inbox/Brief-Arca-Semaine.md` and list all numbered items with concrete action options (add `- [ ]` to a `P-` project, inject standalone task into `0-Inbox/Emails-Actions-Todo.md`, wake/incubate/archive project, or dismiss for 30 days).
   - **Never modify any file or delete the brief before explicit user approval in chat.**
2. **Surgical Execution & Self-Cleaning Purge:**
   - Apply only approved changes (preserving human style in `P-` notes).
   - Log dismissed items in `_Arca-BrainOS/governance.md` (TTL 30 days) and purge expired entries.
   - Delete `0-Inbox/Brief-Arca-Semaine.md` via `rm` to restore *Inbox Zero*.
   - Log a single line in `_Arca-BrainOS/log.md`:
     `[YYYY-MM-DD HH:mm] - AI Action (Briefing): Review completed and Brief-Arca-Semaine purged (X actions routed, Y items dismissed)`
