# 📜 Registre des Décisions d'Architecture (ADR - Arca-BrainOS)

> *Ce dossier héberge l'ensemble des Architectural Decision Records d'Arca-BrainOS selon le modèle standard [[Template-ADR]].*
> *Chaque décision fige un arbitrage structurant pour garantir la pérennité du système et prévenir toute régression future.*

---

### 🏛️ Socle Fondateur v1.0.0 (Rétro-Documenté)

1. [[ADR-001-Portabilite-et-Souverainete-LLM-Agnostique]] : *Portabilité absolue et souveraineté LLM-agnostique (du cloud souverain au 100% local privé via Ollama).*
2. [[ADR-002-Architecture-Decouplee-Moteur-vs-Coffre]] : *Architecture découplée en 2 parties étanches (`_Arca-BrainOS/` vs coffre souverain de l'utilisateur).*
3. [[ADR-003-Ontologie-PARA-Decouplee-au-Write-Time]] : *Ontologie relationnelle au Write-Time (`P-`, `T-`, `Area`) vs dossiers hiérarchiques rigides et RAG naïf.*
4. [[ADR-004-Incubation-GTD-et-Preservation-du-Focus]] : *Sas d'incubation GTD (`1-Projects/_Incubation/`, `status: someday`) pour protéger le focus actif.*
5. [[ADR-005-Cloisonnement-Sanctuarise-Zone-IA]] : *Sanctuarisation de la zone d'écriture IA (`2-Ressources/IA-generated/`) et inviolabilité des notes humaines.*
6. [[ADR-006-Pipeline-Distillation-Decouple-en-4-Temps]] : *Pipeline de distillation modulaire en 4 temps (`arca-distill`) reliant la veille à l'action projet.*
7. [[ADR-007-Dichotomie-Projets-Intellectuels-vs-Monde-Reel]] : *Qualification séparée des projets intellectuels (`themes: [...]`) et des projets du monde réel (`themes: []`).*
8. [[ADR-008-Protocole-Deep-Work-et-Bilan-ROI-Temporel]] : *Encadrement rituel des sessions (`arca-resume`, `arca-close-session`) et mesure mathématique du gain de temps.*
9. [[ADR-009-Modele-Memoire-Frugale-CoALA-4-Niveaux]] : *Architecture de mémoire étagée en 4 strates textuelles frugales (`_Arca-BrainOS/memory.md` < 50 lignes).*

---

### 🚀 Extensions Post-v1.0.0

10. [[ADR-010-Skill-arca-email-process]] : *Passerelle de messagerie hybride (MCP/local), extraction d'actions GTD et gestion supervisée de l'Inbox sans stockage de corps bruts.*
11. [[ADR-011-Adoption-de-la-Licence-MIT-Unique]] : *Abandon du modèle de double licence hybride (AGPLv3 + CC BY-NC-SA 4.0) au profit d'une licence unique universelle MIT sur l'ensemble du dépôt.*
12. [[ADR-012-Skill-arca-task-process]] : *Orchestration GTD des tâches (Tableau de Bord Unique), transfert auto-nettoyant du buffer `Emails-Actions-Todo.md` vers Todoist via MCP (`@doist/todoist-mcp`) et mémoire sidecar `rules-tasks.md`.*
15. [[ADR-015-Skill-arca-solve-et-Deconstruction-Causale]] : *Compétence autonome de résolution de problèmes et causes racines (`arca-solve`), crible des 5 Pourquoi (Toyota / Qonto), sas de chiffrage anti-faux problèmes, scan émotionnel conditionnel et échelle de subsidiarité stricte.* *(Note : les numéros 013-014 sont réservés à des extensions privées hors dépôt public.)*
16. [[ADR-016-Socle-Gouvernance-et-Skill-arca-briefing]] : *Socle de gouvernance hybride (`_Arca-BrainOS/governance.md` + clés YAML `confidentiality: standard|sovereign` & `proactive: true|false` avec héritage projet), et compétence autonome `arca-briefing` (sas auto-nettoyant `0-Inbox/Brief-Arca-Semaine.md`, mode ZDR complet vs mode dégradé sûr).*
