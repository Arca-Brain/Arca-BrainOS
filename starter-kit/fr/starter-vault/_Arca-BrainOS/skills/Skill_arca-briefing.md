# 🛠️ Skill : arca-briefing (Briefing Proactif Saisonnalité, Éphéméride & Projets)

- **Processus de Référence :** [[Process-Pilotage-de-Projets-et-Deep-Work]]
- **ADR de Référence :** [[ADR-016-Socle-Gouvernance-et-Skill-arca-briefing]]
- **Gouvernance :** `_Arca-BrainOS/governance.md` *(modèle neutre : `_Arca-BrainOS/templates/Template-Governance.md`)*

## Déclencheur
Exécute ce workflow lorsque l'utilisateur (ou un orchestrateur planifié, ex : OpenBot, Hermes, OpenClaw, cron CLI) invoque :
- **Temps 1 (Génération silencieuse) :** `arca-briefing` (ou `briefing` / `brain-briefing`) -> génère ou met à jour `0-Inbox/Brief-Arca-Semaine.md`.
- **Temps 2 (Revue interactive & Inbox Zero) :** `arca-briefing review` (ou *"fais-moi ma revue"*) -> passe en revue le brief existant avec l'utilisateur, route les actions validées, enregistre les refus et supprime le brief.

## Objectif
Offrir un radar macro-temporel frugal (< 1 page) réveillant au bon moment les rituels saisonniers des Domaines de vie, les dates clés / éphéméride à J+21, les projets en incubation en résonance et les projets actifs dormants (> 60 jours), dans le strict respect de la politique de confidentialité (`standard` vs `sovereign`) et sans jamais créer de bruit ni de tâches non validées.

---

## 🌱 Mode Bootstrap & Rétrocompatibilité (Migration Douce v1.0 ➔ v1.1+)

1. **Absence de `_Arca-BrainOS/governance.md` :**
   - Si `_Arca-BrainOS/governance.md` n'existe pas encore dans le coffre :
     - En mode interactif : ne pas planter. Proposer à l'utilisateur d'initialiser son socle de gouvernance en scannant ses fiches `3-Domaines-de-vie/*.md`, en générant `_Arca-BrainOS/governance.md` à partir de `_Arca-BrainOS/templates/Template-Governance.md`, et en ajoutant (après accord explicite) les clés YAML `confidentiality` et `proactive` sur ses Domaines.
     - En mode autonome non supervisé : basculer en mode dégradé minimal (lecture seule des Domaines sans écrire dans `governance.md`) et signaler en tête du brief qu'une initialisation interactive est recommandée.
2. **Valeurs par défaut implicites (Zero Breaking Change) :**
   - Tout Domaine de `3-Domaines-de-vie/` dépourvu de clé `confidentiality:` est résolu par défaut en `standard` (sauf qualification `sovereign` dans `governance.md`).
   - Tout Domaine dépourvu de clé `proactive:` est résolu par défaut en `true` (sauf exclusion dans `governance.md`).
   - Tout projet `P-` dépourvu de ces clés hérite automatiquement de ses Domaines parents (`areas:`).

---

## 🛡️ Protocole de Confidentialité & Résolution (Obligatoire avant toute lecture)

1. **Charge `_Arca-BrainOS/governance.md`** et vérifie la nature du moteur d'exécution courant :
   - **Mode Souverain ZDR (Complet) :** Si le moteur courant est un fournisseur Zero Data Retention souverain (ex : Scaleway Paris ZDR) ou une inférence 100 % locale (ex : Ollama) -> tous les Domaines et Projets résolus en `proactive: true` sont lisibles (`standard` + `sovereign`).
   - **Mode Dégradé Sûr (Runner non-ZDR) :** Tout Domaine, note d'éphéméride ou Projet résolu en `confidentiality: "sovereign"` est **strictement exclu** de la lecture et de l'analyse. Un bandeau explicite est inséré en tête du brief :
     > `[!warning] 🛡️ Mode Dégradé Sûr (Runner non-ZDR) : Les domaines et projets qualifiés sovereign ont été exclus. Exécute arca-briefing sur un moteur ZDR souverain ou local pour obtenir le brief complet.`
2. **Règle d'Héritage Projets (`1-Projects/P-*.md` et `_Incubation/`) :**
   - Si un projet déclare explicitement `confidentiality:` (ou `proactive:`) dans son frontmatter -> cette surcharge fait foi.
   - Sinon -> il hérite automatiquement du niveau le plus strict parmi ses Domaines parents (`areas:`) : dès qu'un parent est `sovereign`, le projet est `sovereign` ; dès qu'un parent est `proactive: false`, le projet est `proactive: false`.
   - Projet sans `areas:` -> résolu par défaut en `standard`.
3. **Sanctuarisation :** Tout Domaine ou Projet résolu en `proactive: false` n'est jamais inclus dans le brief.

---

## Workflow Temps 1 : Génération Silencieuse (`arca-briefing`)

1. **Horodatage & Nettoyage du Registre Anti-Répétition :**
   - Récupère la date système du jour (`AAAA-MM-JJ`, jour de la semaine, numéro de semaine).
   - Consulte la section `## 4. Registre Anti-Répétition` de `_Arca-BrainOS/governance.md` et ignore tout item dont la date limite (`Ignorer jusqu'au AAAA-MM-JJ`) est postérieure ou égale à aujourd'hui. **Source unique de vérité :** seule cette section 4 de `governance.md` fait foi ; ne jamais inférer ni écarter d'items en lisant l'historique de `_Arca-BrainOS/log.md`.

2. **Collecte des 4 Signaux (100 % Markdown Pur, Lecture Seule) :**
   - **Signal 1 : Saisonnalité Active & Transitions (J-15)**
     - Scanne les fiches de `3-Domaines-de-vie/*.md` autorisées (`proactive: true` et compatibles avec le mode ZDR courant).
     - Extrait uniquement les éléments pertinents de `## 📅 Agenda Saisonnier` correspondant au mois/saison en cours, les jalons comportant une date explicite proche (mois courant ou mois suivant) et les alertes de transition saisonnière à **J-15**.
   - **Signal 2 : Éphéméride & Dates Clés (Fenêtre J+21)**
     - Lit le pointeur `ephemeride_source` déclaré dans `_Arca-BrainOS/governance.md` (et vérifie la confidentialité de son Domaine parent avant lecture ; si `ephemeride_source` est vide ou absent, omet proprement ce signal).
     - Remonte chaque événement compris entre aujourd'hui et **J+21**, avec le compte à rebours exact (`J-X`) et, le cas échéant, le lien vers une note d'idées associée.
   - **Signal 3 : Réveil Opportun d'Incubation (`1-Projects/_Incubation/`)**
     - Parcourt les fiches autorisées de `1-Projects/_Incubation/` et remonte au maximum **1 à 2 projets** en résonance directe avec la saison active ou une échéance mentionnée dans leur fiche ou leur Domaine parent.
   - **Signal 4 : Projets Actifs Dormants (`last_session > 60 jours`)**
     - Parcourt le frontmatter des projets actifs autorisés dans `1-Projects/P-*.md`.
     - Si `last_session` date de plus de **60 jours** (et que le projet n'est pas dans le registre anti-répétition 30 jours), propose une vérification douce (*continuer, basculer en `_Incubation/` ou archiver*).

3. **Rédaction du Sas Unique `0-Inbox/Brief-Arca-Semaine.md` :**
   - Écrit (ou écrase proprement s'il existait un brief antérieur non traité) le fichier `0-Inbox/Brief-Arca-Semaine.md` (dérogation encadrée [[ADR-016-Socle-Gouvernance-et-Skill-arca-briefing]]).
   - **Plafond strict :** Maximum **1 page** (~30 à 45 lignes utiles), style direct, zéro tiret cadratin.
   - **Règle de silence :** Toute section sans élément pertinent est omise. Si aucun des 4 signaux ne produit d'élément nouveau, consigne simplement *"Rien de nouveau à signaler cette semaine."*
   - **Format du Brief :**
     ```markdown
     ---
     date_generated: "AAAA-MM-JJ"
     mode: "sovereign-zdr" # ou "degraded-standard-only"
     category: "briefing"
     tags:
       - briefing
       - arca-brainos
     ---

     # 🌅 Brief Arca : Semaine du AAAA-MM-JJ

     > *(Si mode dégradé : bandeau d'avertissement non-ZDR ici)*
     > *Lance `arca-briefing review` (ou dis "fais-moi ma revue") pour traiter ce brief en 3 minutes et revenir à Inbox Zero.*

     ## 🍂 Saisonnalité & Rituels du Moment
     - **1.** [[Domaine]] : [Rappel concret du mois / transition J-15]

     ## 🎂 Éphéméride & Dates Clés (J+21)
     - **2.** **[JJ mois] (J-X) :** [Événement / Contact]

     ## 🌱 Projets en Incubation à Réveiller
     - **3.** [[P-Projet-Incube]] : [Motif saisonnier ou date de revue]

     ## 💤 Projets Actifs Dormants (> 60 jours)
     - **4.** [[P-Projet-Dormant]] *(dernière session : AAAA-MM-JJ)* : Archiver, passer en `_Incubation/` ou garder actif ?
     ```
   - **Journalisation :** Ajoute une ligne dans `_Arca-BrainOS/log.md` :
     `[AAAA-MM-JJ HH:mm] - Action IA (Briefing) : Génération de [[Brief-Arca-Semaine]] (Mode: sovereign-zdr|degraded)`

---

## Workflow Temps 2 : Revue Interactive & Inbox Zero (`arca-briefing review`)

1. **Présentation & Arbitrage Numéroté :**
   - Lit `0-Inbox/Brief-Arca-Semaine.md` (s'il n'existe pas, propose d'exécuter le Temps 1 d'abord).
   - Affiche la liste numérotée des items dans le chat et propose pour chaque numéro une action concrète :
     - **Agir sur un projet :** ajouter une tâche `- [ ]` dans un `[[P-...]]` existant.
     - **Action volante :** injecter dans `0-Inbox/Emails-Actions-Todo.md` (pour prise en charge ultérieure par `arca-task-process`).
     - **Réveiller / Dormir / Archiver :** déplacer un projet entre `1-Projects/_Incubation/` et `1-Projects/` ou invoquer `arca-archive-project`.
     - **Ignorer (30 jours) :** consigner dans la section 4 de `_Arca-BrainOS/governance.md` (`Ignorer jusqu'au J+30`).
   - **Règle absolue (Air-Gap Humain) :** Aucune modification de projet `P-`, aucun déplacement et aucune suppression avant validation explicite de l'utilisateur dans le chat (ex : `1: todo, 2: ok P-Projet, 3: ignorer`).

2. **Exécution Chirurgicale & Purge Auto-Nettoyante :**
   - Applique uniquement les décisions validées (respect strict du style humain dans les `P-`).
   - Enregistre les items ignorés dans `_Arca-BrainOS/governance.md` (et purge les anciennes entrées expirées).
   - Une fois tous les items arbitrés, supprime `0-Inbox/Brief-Arca-Semaine.md` via `rm` pour garantir *Inbox Zero*.
   - Journalise sur une ligne dans `_Arca-BrainOS/log.md` :
     `[AAAA-MM-JJ HH:mm] - Action IA (Briefing) : Revue terminée et purge de Brief-Arca-Semaine (X actions routées, Y items ignorés)`
