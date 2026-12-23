# 🛠️ Skill : arca-impact (Impact Analysis & Project Alignment)

- **Reference Process:** [[Process-Media-Ingestion-and-Distillation]]

## Trigger
Execute when user enters `arca-impact` followed by a distilled note, or automatically invoked by `arca-distill`.

## Objective
Analyze a newly distilled note to identify potential impact on active projects (`1-Projects/`) or themes (`2-Ressources/Themes/`), present interactive recommendations, and apply user-validated changes.

## Sequential Execution Workflow
1. **Context Search (with ZDR Privacy Filter):**
   - On any non-ZDR runner, consult `_Arca-BrainOS/governance.md` first. For every `1-Projects/P-*.md` file, read only the YAML frontmatter (`areas:`, `confidentiality:`) before opening its body: strictly skip any project resolved as `sovereign` (explicit override or inherited from a `sovereign` Area).
   - Scan `1-Projects/` for authorized active projects (`P-[Name].md`) and `2-Ressources/Themes/` for related MOCs.
2. **Impact Diagnostic:** Formulate recommendations along 3 axes:
   - 💡 Strategic Alignment / Pivot
   - ⚙️ Tactical Actions / Tasks (`- [ ]`)
   - 🧠 Knowledge to Integrate
3. **Interactive Validation:** Present diagnostic in chat and ask for confirmation before modifying human project files.
4. **Application & Logging:** Apply approved changes to projects and record impact in `## Application & Impact` section of distilled note.
