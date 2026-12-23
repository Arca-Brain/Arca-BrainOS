---
date: "2026-11-11"
title: "ADR-015: Skill arca-solve (Problem Solving & 5 Whys Root Cause Analysis)"
status: "accepted"
tags:
  - adr
  - architecture
  - skills
  - root-cause
  - 5-why
  - lean
scope: "public"
target: "[[P-Sovereign-AI-Project]]"
---

# 📜 ADR-015: Skill `arca-solve` (Problem Solving & 5 Whys Root Cause Analysis)

---

## 1. Context & Problem Statement
With the rise of coding assistants and LLM agents, execution has become nearly free in tokens. This creates a major productivity illusion: humans and AI rush to patch surface symptoms with complex scripts, fragile automations, or bloated dashboards without checking whether the underlying friction is worth solving or what its root cause actually is.

Inspired by Toyotism (5 Whys), product engineering discipline (Qonto), and practical anti-complexity principles, Arca-BrainOS needed an autonomous methodological guardrail that halts immediate over-engineering, quantifies real friction, uncovers root causes, and enforces the lightest possible solution (the "3-euro hook") before allowing any software build.

---

## 2. Decision
Create the standalone skill **`Skill_arca-solve`** (aliases: `brain-solve`, `arca-5why`, `arca-problem`), backed by the official template [[Template-Problem-Resolution]]:

### Core Architectural Principles:
1. **Standalone Skill:** Available at any time outside formal project sessions to tackle operational, personal, or engineering frictions.
2. **Step-by-Step Socratic Dialogue:** Conducted synchronously in short chat rounds to block cognitive shortcuts and force precise articulation.
3. **Friction Quantification & Early Abandonment Guardrail:**
   - Computes objective impact: `Frequency x Unit Cost` (time, money, mental load) and checks alignment with a motivating goal.
   - *Non-problem rule:* If total friction is under 15 minutes/month with no strategic or emotional stakes, the agent recommends immediate abandonment and writes zero files.
4. **Dynamic 5 Whys Causal Deconstruction (3 to 5 rounds):** Challenges surface explanations until a clear structural invariant emerges (missing resource, physical layout flaw, absent rule), without artificially forcing 5 levels.
5. **Conditional Emotional Scan:** Activated only when a task is procrastinated despite a known technical path, surfacing perceived unconscious risks (conflict, rejection, judgment) and rebalancing them with tangible gains.
6. **Strict Subsidiarity Ladder (Anti-Over-Engineering):** Mandatory solution order:
   1. *Elimination:* Drop the task or requirement.
   2. *Physical / Environmental:* Trivial material adjustment at minimal cost.
   3. *Lightweight Process:* Short checklist or written rule.
   4. *Digital / AI (Strict Last Resort):* Only allowed after levels 1, 2, and 3 are ruled out.
7. **Capitalization & Action Routing:** Writes `0-Inbox/Resolution-[Problem-Name].md` after Phase 4 approval, and routes actions to either a target `[[P-...]]` project or `0-Inbox/Emails-Actions-Todo.md` / Todoist MCP.

---

## 3. Consequences & Trade-offs
- **Benefits:** Prevents unnecessary technical debt and fragile scripts, eliminates false problems early, unlocks procrastinated tasks, and compounds organizational learnings.
- **Trade-offs:** Requires 3 to 5 minutes of synchronous human dialogue instead of a one-shot prompt.
