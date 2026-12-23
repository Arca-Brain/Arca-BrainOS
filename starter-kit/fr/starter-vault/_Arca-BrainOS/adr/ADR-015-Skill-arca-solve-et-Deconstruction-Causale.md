---
date: "2026-11-11"
title: "ADR-015 : Compétence arca-solve (Résolution de Problèmes & Déconstruction Causale 5 Pourquoi)"
status: "accepted"
tags:
  - adr
  - architecture
  - skills
  - root-cause
  - 5-why
  - lean
scope: "public"
target: "[[P-Arca-BrainOS]]"
---

# 📜 ADR-015 : Compétence arca-solve (Résolution de Problèmes & Déconstruction Causale 5 Pourquoi)

---

## 1. Contexte & Problématique
Avec la prolifération des assistants de code et des agents LLM (ChatGPT, Claude Code, runners CLI), la capacité d'action est devenue quasi gratuite en tokens. Ce phénomène engendre une illusion majeure de productivité : l'humain et l'IA s'empressent de résoudre immédiatement des symptômes de surface par du code, des automatisations complexes ou des dashboards Notion fragiles, sans vérifier si le problème sous-jacent mérite d'être résolu ni quelle en est la cause racine.

À la suite de la distillation du retour d'expérience de Shubham Sharma ([[AI-Distil-Pourquoi-l-IA-vous-ralentit]]) issu des pratiques de Toyota et de l'ingénierie produit chez Qonto, il est apparu nécessaire de doter Arca-BrainOS d'un garde-fou méthodologique autonome. Ce système doit suspendre le réflexe technologique immédiat, chiffrer la friction réelle, remonter impitoyablement à la cause racine et imposer la solution la plus sobre possible (le "crochet à 3 €") avant d'autoriser tout développement logiciel.

---

## 2. Décision Retenue
Il est acté de créer la compétence unifiée **`Skill_arca-solve`** (alias `brain-solve`, `arca-5why`, `arca-problem`), adossée au template officiel [[Template-Resolution-Probleme]] :

### Principes Architecturaux Structurants :
1. **Compétence Autonome Dédiée :**
   - Accessible à tout moment hors session de projet formelle pour traiter les irritants de la vie quotidienne, de l'organisation ou de l'ingénierie logicielle.
2. **Dialogue Socratique Interactif Pas à Pas :**
   - L'interrogatoire se déroule en micro-rounds successifs dans le chat afin d'empêcher les raccourcis cognitifs et de forcer une formulation rigoureuse.
3. **Sas de Chiffrage & Garde-fou d'Abandon Précoce :**
   - Calcul explicite du coût objectif : Fréquence x Coût unitaire (temps perdu, euros, charge mentale).
   - Test d'alignement avec une vision inspirante (à quoi servira le temps libéré).
   - *Règle du non-problème :* Si le coût estimé est négligeable (< 15 min/mois sans enjeu stratégique), l'agent recommande l'abandon immédiat et ne génère aucun fichier Markdown dans l'Inbox.
4. **Déconstruction Causale par Arrêt Dynamique (3 à 5 Pourquoi) :**
   - L'agent challenge les réponses pour distinguer les symptômes observables du goulet réel. Dès qu'un invariant structurel émerge (défaut de ressource, aménagement matériel, processus absent), l'arbre se scelle sans forcer 5 niveaux artificiels.
5. **Scan Émotionnel Conditionnel :**
   - Activé uniquement lorsque la tâche est évitée ou procrastinée alors que la méthode est théoriquement connue, afin de mettre en lumière les risques inconscients perçus (peur du rejet, du conflit, du jugement) et de rééquilibrer la balance avec les gains tangibles.
6. **Échelle de Subsidiarité Stricte (Anti-Usine à Gaz) :**
   - Ordre obligatoire d'évaluation de la solution :
     1. *Élimination :* Supprimer le besoin ou la tâche.
     2. *Physique / Environnement :* Aménagement matériel simple à coût minime.
     3. *Processus Léger :* Règle de fonctionnement ou checklist écrite.
     4. *Numérique / IA (Dernier recours) :* Automatisation ou script uniquement si les niveaux 1, 2 et 3 sont inopérants.
7. **Livrable Hybride & Routage d'Actions :**
   - Consignation d'une note de capitalisation dans `0-Inbox/Resolution-[Nom-du-Probleme].md` pour archiver l'apprentissage.
   - Routage direct des actions vers le projet actif ciblé (`[[P-...]]`) ou Todoist via le serveur MCP `@doist/todoist-mcp` (avec fallback sur `0-Inbox/Emails-Actions-Todo.md`).

---

## 3. Conséquences & Compromis
- **Bénéfices :**
  - **Élimination de la dette technique :** Empêche le développement d'automatisations ou de scripts superflus qui encombrent le Second Cerveau.
  - **Clarté mentale :** Dissipe l'agitation en distinguant immédiatement les faux problèmes des vrais leviers stratégiques.
  - **Déblocage de l'action :** Neutralise la procrastination par le rééquilibrage rationnel des peurs inconscientes.
  - **Capitalisation pérenne :** Chaque problème résolu enrichit le patrimoine de connaissances d'Arca-BrainOS dans `2-Ressources/Notes/`.
- **Compromis :**
  - Exige un effort cognitif synchrone de 3 à 5 minutes d'échange avec l'IA plutôt qu'un prompt expéditif.

---
