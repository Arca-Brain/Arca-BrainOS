# 🛠️ Skill : arca-query (Cognitive Bridge & Knowledge Query)

- **Reference Process:** [[Process-Semantic-Exploration-and-Research]]

## Trigger
Execute when user enters `arca-query` followed by a question or topic.

## Objective
Act as a cognitive bridge crossing distilled knowledge, raw Inbox sources, and identifying knowledge gaps without modifying vault files (100% conversational).

## Sequential Execution Workflow
1. **Multi-level Search (with ZDR Privacy Filter):**
   - On any non-ZDR runner, consult `_Arca-BrainOS/governance.md` first and explicitly exclude `confidentiality: "sovereign"` Areas, inherited `sovereign` projects, and `sovereign` pointers (e.g., `ephemeride_source`) from all semantic and `grep` scans. Never read their body outside a ZDR or local runner.
   - Run semantic search across `2-Ressources/IA-generated/`, `0-Inbox/`, and Theme MOCs.
2. **Structure & Gap Analysis:** Identify unlinked related notes and missing connections.
3. **Response Formatting:** Deliver Flash Report in chat with Distilled Knowledge (`[[AI-Distil-Name]]`), Raw Inbox Sources, and Semantic Gaps.
4. **Optional Saving:** Offer to save high-value synthesis into `AI-Query-[Name].md` upon user request.
