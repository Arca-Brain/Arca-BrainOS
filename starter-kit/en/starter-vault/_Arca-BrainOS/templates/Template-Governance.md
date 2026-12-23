# 🛡️ Agentic Governance Foundation (Neutral Template)

> *Neutral template meant to be copied and customized as `_Arca-BrainOS/governance.md` (sealed by [[ADR-016-Governance-Foundation-and-Skill-arca-briefing]]).*
> *Defines the privacy policy (`standard` vs. `sovereign`), the proactive autonomy membrane, optional Vault data pointers, and the 30-day anti-repetition registry.*

---

## 1. Short Delegation Constitution (Shared Membrane)

Every agent operating on the vault (reactive or proactive) strictly follows these 5 principles:
1. **Anti-Noise Golden Rule:** A proactive initiative from an agent never turns into an unsolicited request or open loop for the user. If blocked in autonomous mode, the agent stops and logs silently without interrupting.
2. **Zero Irreversible or External Actions:** No message sent to a third party, no financial movement, and no permanent deletion of human notes without explicit approval.
3. **Single Proactive Airlock:** No proactive agent injects tasks directly into `P-` projects or sends intrusive notifications. Proposals converge into `0-Inbox/Brief-Arca-Semaine.md` for user-chosen review.
4. **Silence Rule:** If a section or Area has nothing new to report, omit it. Any item dismissed during review stays silent for 30 days unless new facts emerge.
5. **Preservation of Human Notes:** Never rewrite raw sources or the user's personal voice (per [[ADR-005-Sanctuarized-AI-Zone-Partitioning]]).

---

## 2. Privacy Policy, Data Pointers & Project Inheritance Rule

### Optional Vault Data Pointers (ADR-002 Decoupling)
- **`ephemeride_source`:** `""` *(Optional: path to a birthdays/key-dates note inside `2-Ressources/Notes/`, along with its parent Area for confidentiality inheritance)*

### YAML Privacy Levels (`confidentiality:`)
- **`standard`:** Any regular runner is permitted (e.g., Antigravity / Gemini, Claude Code, OpenCode, etc.).
- **`sovereign`:** Execution allowed **exclusively** on a sovereign European Zero Data Retention engine (e.g., Scaleway Paris ZDR) or 100% local inference (e.g., Ollama). Mechanically excluded on non-ZDR runners (Safe Degraded Mode with warning banner).

### Resolution Rule for Projects (`1-Projects/P-*.md`)
1. **Explicit override wins:** If a project defines `confidentiality:` (or `proactive:`) in its own frontmatter, that value applies.
2. **Automatic inheritance (Strictest-Wins):** Otherwise, the project inherits from its parent Areas (`areas:`). If at least one parent Area is `sovereign`, the project resolves to `sovereign`. If at least one parent Area is `proactive: false`, it resolves to `proactive: false`.
3. **Backward compatibility:** Any Area without explicit keys defaults to `standard` and `proactive: true`.

---

## 3. Life Areas & Mini-Mandates Matrix (Customize to Your Vault)

| Area (`3-Domaines-de-vie/`) | Confidentiality | Proactive | Delegated (Preparatory Autonomy) | Kept by the User (With Reason) |
| :--- | :---: | :---: | :--- | :--- |
| **[[Work]]** | `standard` | `true` | Annual ritual reminders and public methodology monitoring. | External communications, career decisions, and employer confidentiality. |
| **[[Learning]]** | `standard` | `true` | Seasonal rituals, `_Incubation/` wake-up suggestions, and MOC capitalization. | Final reading choices and attention allocation. |
| **[[Health]]** | `sovereign` | `true` | Seasonal preventive milestones and checkup reminders (ZDR/local only). | Medical decisions, appointments, and sensitive clinical data. |
| **[[Finance]]** | `sovereign` | `true` | Tax/seasonal deadline reminders and review prep (ZDR/local only). | 100% of transfers, trades, and financial decisions (irreversible risk). |
| **[[Private-Journal]]** | `sovereign` | `false` | **Zero proactive initiative.** Strictly reactive on demand under ZDR/local. | Sanctuarized intimate reflection space (privacy boundary). |

---

## 4. Anti-Repetition Registry (Dismissed Items, 30-Day TTL)

*Format: `- YYYY-MM-DD | [Type: season/date/incubation/dormant] | [Identifier or [[Note]]] | Ignore until YYYY-MM-DD | [Brief reason]`*

*(Empty registry: no dismissed items currently tracked.)*
