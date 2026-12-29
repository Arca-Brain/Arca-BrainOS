---
date: 2026-12-22
title: "ARCHITECTURE.md: Infrastructure, Sovereignty & Proactivity (Arca-BrainOS)"
description: "Progressive deployment model for Arca-BrainOS: from a local terminal to European ZDR sovereignty, 24/7 mobility, and governed proactive AI agents."
tags:
  - architecture
  - infrastructure
  - zdr
  - governance
  - arca-brainos
status: "#completed"
---

# 🏗️ ARCHITECTURE: From Local Laptop to Sovereign Proactive Agents

<p align="center">
  <img src="assets/arcabrain_banner.jpg" alt="Arca-BrainOS Architecture Banner" width="100%">
</p>

🇫🇷 **[Lire la version française (ARCHITECTURE.fr.md)](ARCHITECTURE.fr.md)**

> 💬 *TLDR: Your Markdown vault never changes. Only the execution infrastructure around it grows in stages alongside your usage: reactive on a laptop, sovereign with ZDR, mobile on a 24/7 server, then proactive AI agents under strict governance.*

> 🧭 **Context Note:** The progression below reflects my personal path and infrastructure choices around Arca-BrainOS. I have not yet written a dedicated tutorial covering the full server and Docker plumbing, but if you want to discuss this setup or would find a dedicated guide useful, feel free to reach out (via repository *Discussions* or *Issues*). Detailed workshop notes on these four stages will also be published progressively on **[Arca Letters](https://arcaletters.substack.com/)**.

---

## 1. Key Concepts: Sovereignty & ZDR

Before diving into infrastructure, two concepts anchor Arca-BrainOS privacy architecture:
* **Sovereign (`sovereign`):** Inference hosted in **Europe (outside the US Cloud Act)** or executed **100% locally** on your own hardware, keeping full legal and technical control over sensitive topics.
* **ZDR (*Zero Data Retention*):** Contractual and technical guarantee that prompts are processed strictly in volatile memory (RAM), with zero log storage and zero reuse for model training.

Arca-BrainOS strictly decouples **what endures** (your Markdown vault + the `_Arca-BrainOS/` engine folder) from **what executes** (the AI model, hardware, and orchestrator). You can stay at Stage 1 forever or climb to Stage 4 without ever migrating your notes.

| Stage | Usage & Mode | Infrastructure | What Unlocks |
| :--- | :--- | :--- | :--- |
| **1. Local Laptop** | Deep Work, capture, and distillation (*100% Pull*) | PC/Mac + Obsidian + CLI/Desktop *(Antigravity, Claude Code, OpenCode, Cursor)* | 80% of the value in 5 minutes, zero server, local Git. |
| **2. Sovereign & ZDR** | Handle health, finance, and private reflection safely (*right from your laptop*) | Same laptop + dual routing `standard` / `sovereign` *(Scaleway Paris ZDR, Mistral, OVHcloud, or local Ollama)* | European sovereignty (outside US Cloud Act) and ZDR without blowing up your budget. |
| **3. Mobile & 24/7** | Smartphone capture on the go, permanent access with laptop off | Lightweight server or NAS Docker + orchestrator *(OpenBot, Hermes, OpenClaw)* + **Syncthing** + Git | Zero-friction mobile ubiquity, role-based agents, and 3-2-1 backup. |
| **4. Governed Proactivity** | Context prep, Life Area seasonality, filtered monitoring (*Controlled Push*) | Scheduled AI agents + `_Arca-BrainOS/governance.md` + single anti-noise airlock | Agents that prepare the ground without ever spamming or creating stray tasks. |

---

## 2. A Concrete Personal Evolution Example

To make these four stages tangible, here is how my own setup evolved through real daily use:

1. **Stage 1 (Starting on a Laptop):** I started 100% locally on my laptop (Obsidian + WSL + Antigravity CLI) on a standard subscription. That was more than enough for months to stabilize my skills, distill readings, and measure a clear speed gain across projects.
2. **Stage 2 (Adding Local ZDR Sovereignty):** As soon as I wanted AI help on sensitive personal topics (health, personal finance, deep personal reflection), I added **OpenCode connected to Scaleway Generative APIs Paris** (open-weight models under strict ZDR, outside the US Cloud Act) directly on the same laptop (via OpenCode). I keep my standard flat-rate runner for everyday non-sensitive volume, and switch to Scaleway ZDR whenever the topic calls for it.
3. **Stage 3 (24/7 Mobility on a Home NAS):** To use my 2ndBrain on the go, for example capturing raw ideas or YouTube videos from my phone without keeping my laptop awake, I deployed an agent orchestrator (**OpenBot**) in Docker on a **home NAS**, synced to my vault via **Syncthing** (encrypted peer-to-peer sync, zero third-party cloud) plus a bare Git repository. It runs role-specialized agents (a generalist, a mobile capture agent, and a distiller).
4. **Stage 4 (Proactive & Governed AI Agents):** Finally, I added a dedicated agent pinned to **Scaleway Paris ZDR** running **scheduled AI routines** (e.g., a weekly Sunday evening pass) to surface seasonal rituals and prepare a short review in a single airlock file, with zero intrusive notifications.

---

## 3. The Unified Governance Model (version v1.1)

As soon as AI agents run across multiple engines or operate proactively, two questions become essential: **what data is a model allowed to read?** and **what initiatives is an agent allowed to take?**

* **Data Governance (Confidentiality & Inheritance):** Each Life Area (`3-Domaines-de-vie/*.md`) carries two simple YAML keys: `confidentiality: standard | sovereign` and `proactive: true | false`. Any project `P-` automatically inherits the **strictest** level among its parent Areas (`areas:`), with an optional explicit YAML override for exceptions. On a non-ZDR runner, all `sovereign` content is mechanically excluded (*Safe Degraded Mode*).
* **Delegation Governance (A Membrane Rather Than a Wall):** `_Arca-BrainOS/governance.md` (instantiated from `Template-Governance.md`) establishes five simple rules: no proactive AI initiative ever turns into an unsolicited request for the human; zero external or irreversible actions without explicit approval; no unrequested tasks injected into `P-` projects; a silence rule when nothing is new; and a 30-day anti-repetition log for dismissed items. Each Life Area states in one line what is delegated and what the user keeps along with the reason (an area set to `proactive: false` remains 100% reactive and sanctuarized).

---

## 4. Backward Compatibility & Smooth Upgrade (`v1.0` ➔ `v1.1`)

`v1.1.0` is a minor release with **100% backward compatibility (Zero Breaking Changes)**:
* **Implicit Defaults:** Without explicit YAML keys, any existing Area defaults to `standard` and `proactive: true`. No existing `P-` project file needs to be modified.
* **Guided Bootstrap:** If `_Arca-BrainOS/governance.md` is missing in a `v1.0` vault, the agent detects it automatically, scans your existing Areas, and offers to generate your initial governance matrix in one step.
* **Engine vs. Data Separation:** Personal notes (such as a key dates or birthdays directory) remain inside your Vault, never inside `_Arca-BrainOS/`; `governance.md` holds only an optional pointer.
