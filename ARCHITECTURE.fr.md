---
date: 2026-12-22
title: "ARCHITECTURE.fr.md : Infrastructure, Souveraineté & Proactivité (Arca-BrainOS)"
description: "Modèle de déploiement progressif d'Arca-BrainOS : du terminal local à la souveraineté européenne ZDR, la mobilité 24/7 et les agents IA proactifs gouvernés."
tags:
  - architecture
  - infrastructure
  - zdr
  - gouvernance
  - arca-brainos
status: "#completed"
---

# 🏗️ ARCHITECTURE : Du Laptop Local aux Agents Proactifs Souverains

<p align="center">
  <img src="assets/arcabrain_banner.jpg" alt="Bannière Architecture Arca-BrainOS" width="100%">
</p>

🇬🇧 **[Read the English version (ARCHITECTURE.md)](ARCHITECTURE.md)**

> 💬 *TLDR : Votre coffre Markdown ne change jamais. Seule l'infrastructure qui l'exécute évolue par paliers avec votre usage : réactif sur laptop, souverain en ZDR, mobile et sur serveur 24/7, puis agent AI proactif sous gouvernance stricte.*

> 🧭 **Note de contexte :** La trajectoire ci-dessous reflète mon propre parcours et mes choix d'infrastructure personnels autour d'Arca-BrainOS. Je n'ai pas encore rédigé d'article ou de tutoriel détaillé sur toute cette partie serveur/Docker, mais si vous souhaitez échanger sur cette architecture ou si un guide dédié vous intéresse, n'hésitez pas à me contacter (via les *Discussions* ou *Issues* du dépôt). Des retours d'atelier détaillés sur ces quatre paliers seront également publiés au fil de l'eau sur **[Arca Letters](https://arcaletters.substack.com/)**.

---

## 1. Repères Clés : Souveraineté & ZDR

Avant de parler d'infrastructure, deux notions guident l'architecture de confidentialité d'Arca-BrainOS :
* **Souverain (`sovereign`) :** Inférence hébergée en **Europe (hors US Cloud Act)** ou exécutée **100 % en local** sur votre propre matériel, afin de garder une maîtrise juridique et technique totale sur vos sujets sensibles.
* **ZDR (*Zero Data Retention*) :** Garantie contractuelle et technique que vos requêtes sont traitées uniquement en mémoire vive (RAM), sans stockage de journaux ni réutilisation pour entraîner des modèles.

Arca-BrainOS découple strictement **ce qui dure** (votre coffre Markdown + le dossier moteur `_Arca-BrainOS/`) de **ce qui exécute** (le modèle d'IA, la machine, l'orchestrateur). Vous pouvez rester au Palier 1 indéfiniment ou monter jusqu'au Palier 4 sans jamais migrer vos notes.

| Palier                   | Usage & Mode                                                                                | Infrastructure                                                                                                | Ce qui se débloque                                                                   |
| :----------------------- | :------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------ | :----------------------------------------------------------------------------------- |
| **1. Local Laptop**      | Deep Work, capture et distillation (*100 % Pull*)                                           | PC/Mac + Obsidian + CLI/Desktop *(Antigravity, Claude Code, OpenCode, Cursor)*                                | 80 % de la valeur en 5 minutes, zéro serveur, Git local.                             |
| **2. Souverain & ZDR**   | Traiter santé, finances et sphère intime sans fuite (*dès le laptop*)                       | Même laptop + routage dual `standard` / `sovereign` *(Scaleway Paris ZDR, Mistral, OVHcloud ou Ollama local)* | Souveraineté européenne (hors US Cloud Act) et ZDR sans exploser le budget.          |
| **3. Mobile & 24/7**     | Capture smartphone en marchant, accès permanent PC éteint                                   | Serveur léger ou NAS Docker + orchestrateur *(OpenBot, Hermes, OpenClaw)* + **Syncthing** + Git               | Ubiquité mobile zéro-friction, agents spécialisés et sauvegarde 3-2-1.               |
| **4. Proactif Gouverné** | Préparation du contexte, saisonnalité des domaines de vie, veille filtrée (*Push contrôlé*) | Agents IA sur routines planifiées + `_Arca-BrainOS/governance.md` + sas unique anti-bruit                     | Des agents qui préparent le terrain sans jamais spammer ni créer de tâches sauvages. |

---

## 2. Un Exemple Concret d'Évolution Personnelle

Pour rendre ces quatre paliers tangibles, voici comment mon propre système a évolué au fil de l'usage réel :

1. **Palier 1 (Démarrage sur Laptop) :** J'ai commencé 100 % sur mon PC portable (Obsidian + WSL + terminal Antigravity CLI) avec un forfait standard. Cela m'a suffi pendant plusieurs mois pour stabiliser mes skills, distiller mes lectures et obtenir un gain de vitesse mesurable sur mes projets.
2. **Palier 2 (Bascule Souveraine ZDR en Local) :** Dès que j'ai voulu utiliser l'IA sur des sujets personnels sensibles (santé, patrimoine, réflexion intime), j'ai ajouté **OpenCode connecté à Scaleway Generative APIs Paris** (modèles open-weights en ZDR strict, hors US Cloud Act) directement sur le même laptop (via open-code). Je garde mon forfait standard pour le volume quotidien non sensible, et je bascule sur Scaleway ZDR uniquement quand le sujet l'exige.
3. **Palier 3 (Mobilité 24/7 sur NAS) :** Pour utiliser mon 2ndBrain en mobilité, par exemple capturer des idées ou des vidéos YouTube depuis mon smartphone sans laisser mon PC allumé, j'ai déployé un orchestrateur d'agents (**OpenBot**) en Docker sur un **NAS domestique** relié à mon coffre via **Syncthing** (synchronisation pair-à-pair chiffrée, zéro cloud tiers) et un dépôt nu Git. J'y fais tourner des agents par rôle (un généraliste, un agent de capture mobile, un distillateur).
4. **Palier 4 (Agents IA Proactifs & Gouvernés) :** Enfin, j'ai ajouté un agent dédié épinglé sur **Scaleway Paris ZDR** qui exécute des **routines planifiées** (ex : une passe hebdomadaire le dimanche soir) pour réveiller mes rituels saisonniers et préparer une revue courte dans un sas unique, sans aucune notification intrusive.

---

## 3. Le Modèle de Gouvernance Unifié (version v1.1)

Dès que des agents IA tournent sur plusieurs moteurs ou de façon proactive, deux questions deviennent centrales : **quelles données un modèle a-t-il le droit de lire ?** et **quelles initiatives un agent a-t-il le droit de prendre ?**

* **Gouvernance Data (Confidentialité & Héritage) :** Chaque Domaine (`3-Domaines-de-vie/*.md`) porte deux clés YAML simples : `confidentiality: standard | sovereign` et `proactive: true | false`. Un projet `P-` hérite automatiquement du niveau **le plus strict** de ses Domaines parents (`areas:`), avec possibilité de surcharge explicite en cas d'exception. Sur un runner non-ZDR, tout contenu `sovereign` est exclu mécaniquement (*Mode Dégradé Sûr*).
* **Gouvernance de la Délégation (Une Membrane plutôt qu'un Mur) :** Le fichier `_Arca-BrainOS/governance.md` (instancié depuis `Template-Governance.md`) pose cinq règles simples : aucune initiative proactive d'un agent IA ne devient une demande non sollicitée ; zéro action externe ou irréversible sans validation ; aucune création sauvage de tâches dans les projets `P-` ; règle de silence s'il n'y a rien de neuf ; registre anti-répétition (30 jours) pour les items ignorés. Chaque Domaine précise en une ligne ce qui est confié et ce que l'utilisateur garde avec sa raison (un domaine marqué `proactive: false` reste 100 % réactif et sanctuarisé).

---

## 4. Rétrocompatibilité & Migration Douce (`v1.0` ➔ `v1.1`)

`v1.1.0` est une version mineure **100 % rétrocompatible (Zero Breaking Change)** :
* **Valeurs par défaut implicites :** Sans clé YAML explicite, un Domaine est résolu en `standard` et `proactive: true`. Aucun projet `P-` existant n'a besoin d'être modifié.
* **Initialisation guidée :** Si `_Arca-BrainOS/governance.md` est absent d'un coffre `v1.0`, l'agent le détecte automatiquement, scanne vos Domaines existants et propose de générer votre matrice initiale en une étape.
* **Étanchéité Moteur / Données :** Vos notes personnelles (ex : répertoire de dates clés) restent dans votre Vault, jamais dans `_Arca-BrainOS/` ; `governance.md` ne conserve qu'un pointeur optionnel.
