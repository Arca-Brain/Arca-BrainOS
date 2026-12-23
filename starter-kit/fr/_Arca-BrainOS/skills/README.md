# 🛠️ Catalogue des Skills (Compétences Agentiques Arca-BrainOS)

> *Ce dossier héberge l'ensemble des compétences agentiques exécutables par Antigravity et déclarées dans [[AGENTS.md]].*

---

### 📥 1. Cluster Inbox & Aiguillage : [[Process-Inbox-Clean-et-Dispatch]]
- [[Skill_arca-inbox-process]] : *Triage, nettoyage YAML et routage automatique des notes brutes dans `0-Inbox/`.*
- [[Skill_arca-organize-idea]] : *Qualification et structuration des notes d'idées brutes sans altération du texte d'origine.*
- [[Skill_arca-create-note]] : *Instanciation assistée et interactive de Projets (P- actifs ou en incubation), Thèmes (T-) ou Domaines (Area) avec validation humaine, chaînage automatique des thèmes et scan de justification.*
- [[Skill_arca-email-process]] : *Triage GTD en 3 lots des emails de l'Inbox (bruit, références, actions projets ou buffer), sécurisation Gmail via MCP et mémoire de règles [[rules-email]].*
- [[Skill_arca-task-process]] : *Orchestration GTD des tâches sur Tableau de Bord Unique, transfert auto-nettoyant du buffer `0-Inbox/Emails-Actions-Todo.md` vers Todoist via MCP, triage de l'Inbox mobile et mémoire de règles [[rules-tasks]].*

### 🧪 2. Cluster Distillation & Médias : [[Process-Ingestion-et-Distillation-de-Medias]]
- [[Skill_arca-distill]] : *Master skill d'orchestration pour l'ingestion de sources brutes (synthèse, ancrage, archivage, impact).*
- [[Skill_arca-synthesize]] : *Rédaction de la synthèse conceptuelle structurée `AI-Distil-[Nom]`.*
- [[Skill_arca-converge]] : *Intégration structurelle dans les Thèmes (`T-`), activation des wikilinks et mise à jour d'index.*
- [[Skill_arca-impact]] : *Analyse d'impact interactive proposant des tâches concrètes pour les projets `P-`.*
- [[Skill_arca-youtube]] : *Extraction de la transcription YouTube et création de la note brute dans `0-Inbox/Youtube/`.*

### 🔍 3. Cluster Exploration & Maintenance : [[Process-Exploration-Semantique-et-Recherche]] & [[Process-Audit-et-Maintenance-du-Vault]]
- [[Skill_arca-query]] : *Pont cognitif et recherche sémantique à la demande croisant sources distillées et Inbox.*
- [[Skill_arca-audit]] : *Diagnostic de santé du Vault (ratio PARA, orphelines, ghost links) et consolidation du ROI Projets.*
- [[Skill_arca-test-suite]] : *Banc d'essai agentique et suite de tests de non-régression automatisés sur fixtures ([[Process-Test-et-Evaluation-Agentique]]).*

### 🪵 4. Cluster Deep Work & Session : [[Process-Pilotage-de-Projets-et-Deep-Work]] & [[Process-Capitalisation-et-Synthese-MOC]]
- [[Skill_arca-resume]] : *Démarrage et cadrage cognitif avant un run de Deep Work avec initialisation du journal.*
- [[Skill_arca-briefing]] : *Briefing proactif macro-vie (saisonnalité des Domaines, éphéméride J+21, réveil `_Incubation/` et projets dormants > 60j) avec gouvernance ZDR/standard et revue auto-nettoyante.*
- [[Skill_arca-close-session]] : *Clôture de session, bilan temporel/ROI IA, mise à jour des tâches, journal de bord et sauvegarde Git adaptative.*
- [[Skill_arca-archive-project]] : *Clôture finale, audit des tâches, capitalisation d'apprentissage et archivage physique vers 4-Archives/Projets/ ([[Process-Archivage-de-Projet]]).*
- [[Skill_arca-grill]] : *Crible socratique par rounds (arbre de conception et frontière de décisions) pour challenger et verrouiller l'architecture avant implémentation.*
- [[Skill_arca-solve]] : *Résolution de problèmes et causes racines par la méthode des 5 Pourquoi (Toyota / Qonto), sas de chiffrage anti-faux problèmes, scan émotionnel conditionnel et échelle de subsidiarité minimale.*
- [[Skill_arca-adr]] : *Enregistrement et scellement d'une décision d'architecture dans `_Arca-BrainOS/adr/` selon le template standard.*
