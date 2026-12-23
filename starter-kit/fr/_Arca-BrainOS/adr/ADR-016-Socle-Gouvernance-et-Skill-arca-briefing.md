---
date: "2026-12-21"
title: "ADR-016 : Socle de Gouvernance (Data & Délégation) et Skill arca-briefing"
status: "accepted"
tags:
  - adr
  - architecture
  - arca-brainos
  - gouvernance
  - proactivite
target: "[[P-Arca-BrainOS]]"
---

# 📜 ADR-016 : Socle de Gouvernance (Data & Délégation) et Skill `arca-briefing`

---

## 1. Contexte & Problématique
Avec l'arrivée d'orchestrateurs d'agents persistants ou planifiés (ex : OpenBot, Hermes, OpenClaw, cron CLI, OpenCode ou Claude Code) et le passage progressif d'un OS cognitif réactif vers une proactivité utile, deux manques structurants sont apparus :
1. **Absence de cadre unifié Data + Délégation :** Les Domaines de vie (`3-Domaines-de-vie/`) mélangent des contenus sensibles (santé, finances, sphère intime ou relationnelle) et des contenus standards (apprentissage, créativité, voyages, logistique), sans règle déclarative permettant à un agent de savoir s'il est autorisé à lire un domaine selon la souveraineté du moteur d'inférence ni quelle initiative lui est confiée.
2. **Dormance de la strate macro-temporelle :** Les fiches Domaines contiennent un `## 📅 Agenda Saisonnier`, le coffre peut inclure un registre de dates clés / éphéméride, un sas `1-Projects/_Incubation/` et des dates `last_session`, mais aucune compétence ne réveille proactivement ces signaux au bon moment sans créer de bruit.

Ce cadrage a été verrouillé par un crible socratique (`arca-grill`) en 3 rounds, dans la continuité des principes de subsidiarité, de mandat écrit (membrane vs mur de permissions) et de mise en place continue du contexte.

---

## 2. Décision Retenue

### 2.1. Socle de Gouvernance Hybride (`governance.md` + Clés YAML Write-Time)
1. **Clés YAML canoniques sur les Domaines (`3-Domaines-de-vie/*.md` et `Template-Area.md`) :**
   - `confidentiality: "standard"` *(tout runner habituel autorisé)* ou `"sovereign"` *(moteur souverain Zero Data Retention, ex : Scaleway Paris ZDR, ou inférence 100 % locale, ex : Ollama, uniquement)*.
   - `proactive: true` ou `false` *(autorise ou interdit toute passe proactive sur le domaine)*.
2. **Règle d'Héritage & Surcharge sur les Projets (`1-Projects/P-*.md`) :**
   - **Surcharge prioritaire :** Si un projet `P-` déclare explicitement `confidentiality:` (ou `proactive:`) dans son frontmatter YAML, cette valeur fait foi.
   - **Héritage automatique (Principe du plus strict) :** Sinon, le projet hérite de ses Domaines parents (`areas:`). Dès qu'au moins un Domaine parent est `sovereign`, le projet est résolu en `sovereign`. Dès qu'au moins un Domaine parent est `proactive: false`, le projet est résolu en `proactive: false`.
   - **Rétrocompatibilité (Valeurs par défaut implicites) :** Tout Domaine existant sans clé `confidentiality:` est résolu par défaut en `standard` (sauf surcharge dans `governance.md`) ; sans clé `proactive:`, il est résolu en `true`. Aucun fichier `P-` existant n'exige de migration obligatoire.
3. **Fichier socle `_Arca-BrainOS/governance.md` (instancié à partir de `Template-Governance.md`) :**
   - Situé à la racine de `_Arca-BrainOS/` (au même niveau que `memory.md`, `rules-email.md`, `rules-tasks.md`).
   - Centralise : la constitution courte commune (règle d'or anti-bruit, membrane d'autonomie), le pointeur optionnel vers la note d'éphéméride/anniversaires située dans le Vault (respect strict d'[[ADR-002-Architecture-Decouplee-Moteur-vs-Coffre]]), la matrice des Domaines avec mini-mandats (*confié / gardé + raison*), et le registre anti-répétition (TTL 30 jours des items ignorés).

### 2.2. Compétence Autonome `Skill_arca-briefing.md` (100 % Markdown Pur & Agnostique)
1. **Autonomie & Portabilité (ADR-001) :** Nouveau skill autonome `Skill_arca-briefing.md` (radar macro-vie), distinct d'`arca-resume` (micro-projet), conçu en **100 % Markdown pur** sans dépendance à un script externe ni à un orchestrateur particulier (exécutable en CLI manuelle ou en routine planifiée via OpenBot, Hermes, OpenClaw, cron, etc.).
2. **Mode Bootstrap Rétrocompatible (Zero Breaking Change) :** Si `_Arca-BrainOS/governance.md` n'existe pas encore (ex : migration douce depuis v1.0.0), le skill ne plante pas et propose un assistant d'initialisation interactif en 1 étape basé sur `Template-Governance.md`.
3. **Sas unique auto-nettoyant (Dérogation encadrée à ADR-005) :**
   - Fichier cible unique : `0-Inbox/Brief-Arca-Semaine.md` (exclu du scan brut d'`arca-inbox-process`, sur le modèle du buffer `Emails-Actions-Todo.md` scellé par [[ADR-012-Skill-arca-task-process]]).
   - **Temps 1 (`arca-briefing`) :** Génère ou écrase proprement `0-Inbox/Brief-Arca-Semaine.md` (< 1 page max, règle de silence si une section n'a rien de neuf).
   - **Temps 2 (`arca-briefing review`) :** Revue interactive pas à pas routant les actions validées vers les `P-` ou `0-Inbox/Emails-Actions-Todo.md`, réveillant éventuellement un projet `_Incubation/`, consignant les refus dans `_Arca-BrainOS/governance.md` (TTL 30 jours), puis supprimant `0-Inbox/Brief-Arca-Semaine.md` (`rm`) pour maintenir *Inbox Zero*.
4. **Les 4 signaux couverts :**
   - Saisonnalité active (`## 📅 Agenda Saisonnier` du mois en cours + alerte transition à **J-15**).
   - Éphéméride & Dates clés (note pointée par `governance.md`, fenêtre glissante **J+21**, si configurée).
   - Projets en `1-Projects/_Incubation/` en résonance saisonnière ou date inscrite (max 1 à 2).
   - Projets actifs dormants (`1-Projects/P-*.md` avec `last_session` > **60 jours**, max 1 rappel / 30 jours).
5. **Sécurité d'Exécution (Mode Souverain ZDR vs Mode Dégradé Sûr) :**
   - **Exécution complète :** Uniquement sur un moteur souverain Zero Data Retention (ex : Scaleway ZDR, Ollama local) piloté en CLI ou par un agent planifié dédié.
   - **Mode dégradé sûr (runner non-ZDR) :** Bandeau d'avertissement explicite en tête du brief et exclusion mécanique de tous les domaines et projets résolus en `sovereign`.

---

## 3. Conséquences & Compromis
- **Bénéfices immédiats :**
  - Protection claire et héritée des données sensibles sans alourdir chaque note projet `P-`.
  - 100 % rétrocompatible (version mineure SemVer `v1.1.0`, zéro casse sur les coffres `v1.0.0`).
  - Portable sur tout runner ou orchestrateur (CLI, OpenBot, Hermes, OpenClaw, cron) et réutilisable comme socle pour de futurs skills proactifs (veille, intendance, etc.).
- **Compromis & Contraintes assumés :**
  - Dérogation ciblée et documentée à ADR-005 pour le fichier tampon unique `0-Inbox/Brief-Arca-Semaine.md`.
  - Le respect de la barrière `sovereign` repose sur la configuration du runner/agent proactif et le protocole d'auto-contrôle du skill.
  - Les garde-fous mécaniques de publication open-source (ex : Git Hook anti-fuite) sont volontairement dissociés dans un chantier séparé.

---

## 4. Alternatives Écartées
- **Fusion dans `arca-resume` :** Écartée pour ne pas surcharger le cadrage micro-tactique d'une session projet.
- **Dépôt dans `2-Ressources/IA-generated/` :** Écarté au profit d'un sas actionnable auto-nettoyant dans `0-Inbox/` cohérent avec le rituel *Inbox Zero* et le pattern ADR-012.
- **Mot-clé YAML `cloud` (vs `sovereign`) :** Écarté car ambigu (un fournisseur ZDR européen est aussi du cloud) ; remplacé par `standard` vs `sovereign`.
- **Déplacement des notes personnelles (anniversaires) dans `_Arca-BrainOS/` :** Écarté pour respecter strictement le découplage moteur vs données personnelles (ADR-002) ; seul un pointeur est conservé dans `governance.md`.
- **Micro-script Python de parsing de dates dès le Palier 1 :** Écarté pour préserver la portabilité 100 % Markdown (ADR-001) sur un volume réduit.

---

## 5. Références & Liens
- Notes associées : [[P-Arca-BrainOS]], [[Brainstorm-Architecture-Agentique-Proactive-et-Gouvernance-Phase-4]]
- Compétences & fichiers liés : [[Skill_arca-briefing]], [[Skill_arca-inbox-process]], [[Template-Governance]], [[Template-Area]], [[Template-Projet]], `_Arca-BrainOS/governance.md`, [[ADR-001-Portabilite-et-Souverainete-LLM-Agnostique]], [[ADR-002-Architecture-Decouplee-Moteur-vs-Coffre]], [[ADR-005-Cloisonnement-Sanctuarise-Zone-IA]], [[ADR-012-Skill-arca-task-process]]
