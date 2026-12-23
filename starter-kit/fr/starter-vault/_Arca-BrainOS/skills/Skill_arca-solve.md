# 🛠️ Skill : arca-solve (Résolution de Problèmes & Déconstruction Causale 5 Pourquoi)

- **Processus de Référence :** [[Process-Pilotage-de-Projets-et-Deep-Work]] & [[Process-Inbox-Clean-et-Dispatch]]
- **Décision d'Architecture :** [[ADR-015-Skill-arca-solve-et-Deconstruction-Causale]]
- **Inspiration Méthodologique :** Framework Shubham Sharma ([[AI-Distil-Pourquoi-l-IA-vous-ralentit]]), Toyotisme (5 Whys) & Culture Produit Qonto

## Déclencheur
Exécute ce workflow lorsque l'utilisateur tape la commande `arca-solve` (ou ses alias `brain-solve`, `arca-5why`, `arca-problem`), suivie ou non de la description d'une friction, d'un problème opérationnel, personnel ou d'ingénierie.

## Objectif
Agir comme un sparring-partner socratique d'hygiène anti-complexité. L'IA suspend immédiatement toute envie de coder, d'automatiser ou de créer une usine à gaz logicielle. Elle force une qualification objective de la friction (coût vs fréquence), déconstruit le symptôme pas à pas par la méthode des 5 Pourquoi jusqu'à la cause racine, neutralise les éventuels blocages émotionnels inconscients, et impose la solution minimale la plus sobre (le "crochet à 3 €") avant de router les actions concrètes.

---

## Workflow d'Exécution Séquentiel (Dialogue Pas à Pas)

L'interaction se déroule impérativement de manière synchrone et cadencée dans le chat. L'IA n'écrit aucun fichier Markdown avant la validation finale de la solution en Phase 5.

### 🛑 Phase 1 : Sas de Qualification & Chiffrage de la Friction
1. Si l'utilisateur n'a pas fourni de description complète dans son invite, lui demander de formuler en une ou deux phrases le problème rencontré.
2. Poser simultanément les 3 questions de qualification :
   - **Fréquence :** À quel rythme cette friction survient-elle (par jour, par semaine, par mois) ?
   - **Coût Unitaire Estimé :** Combien de temps perdez-vous à chaque occurrence, ou quel est l'impact en argent et en charge mentale ?
   - **Alignement avec la Vision :** Si ce temps ou cette charge est libéré, vers quelle activité hautement inspirante sera-t-il réinvesti ?
3. **Garde-fou d'Abandon Précoce (Faux Problèmes) :**
   - Calculer le produit : `Coût Annuel = Fréquence x Coût Unitaire`.
   - Si la friction représente moins de 15 minutes par mois et ne comporte aucun enjeu émotionnel ou stratégique, acter un **abandon franc et immédiat** dans le chat :
     > "🛑 **Faux problème détecté :** Le coût cumulé de cette friction est négligeable (< 15 min/mois). Chercher à la résoudre vous coûterait plus de charge cognitive que le problème lui-même. Recommandation : tolérer ce micro-désagrément et préserver votre focus. Session close sans création de fichier."
   - Stopper le workflow si l'abandon est confirmé.

---

### 🔍 Phase 2 : Déconstruction Causale des 5 Pourquoi (Toyota / Qonto)
Si le problème est qualifié, engager l'interrogatoire causal pas à pas :
1. Partir du symptôme initial formulé par l'humain.
2. Poser un seul "Pourquoi ?" à la fois dans le chat en challengeant la réponse précédente pour démasquer les rationalisations faciles ou les fausses pistes d'outillage.
3. **Principe d'Arrêt Dynamique (3 à 5 rounds) :**
   - Ne pas forcer artificiellement 5 niveaux si la cause racine émerge plus tôt.
   - Dès que la réponse identifie un invariant structurel net (absence de ressource dédiée, défaut d'aménagement d'environnement physique, absence d'accord explicite ou de règle écrite), sceller la chaîne :
     > "🎯 **Cause Racine Identifiée :** [Synthèse du facteur limitant structurel en une phrase]."

---

### ⚖️ Phase 3 : Scan Émotionnel Conditionnel (Tâches Procrastinées)
Avant d'arbitrer la solution, poser la question d'aiguillage :
> *"Cette tâche est-elle repoussée depuis longtemps alors que la marche à suivre technique est déjà connue ?"*

- **Si NON (Problème matériel ou technique pur) :** Passer directement à la Phase 4.
- **Si OUI (Évitement / Résistance psychologique) :**
  1. Sonder les **risques inconscients perçus** : peur du conflit, peur du rejet, peur du jugement, menace sur l'image de soi ou syndrome du bon élève.
  2. Procéder au **rééquilibrage objectif** : lister 3 bénéfices tangibles immédiats pour dégonfler rationnellement les coûts émotionnels perçus par le cerveau.

---

### 🛠️ Phase 4 : Arbitrage de la Solution Minimale (Échelle de Subsidiarité Stricte)
L'agent soumet obligatoirement la recherche de solution à l'échelle de subsidiarité inverse :

1. **Niveau 1 (Élimination) :** Peut-on simplement supprimer la tâche, renoncer au livrable ou dire non ?
2. **Niveau 2 (Physique / Environnement - Règle du Crochet à 3 €) :** Existe-t-il un aménagement matériel trivial (déplacer un objet, installer un rangement fixe, changer de pièce, couper les notifications) éliminant définitivement la friction ?
3. **Niveau 3 (Processus Léger) :** Une checklist courte, une convention écrite ou une règle opérationnelle claire suffit-elle ?
4. **Niveau 4 (Numérique / IA - Dernier Recours Exclusif) :** Une automatisation, un script ou un prompt n'est autorisé QUE si les Niveaux 1, 2 et 3 ont été formellement examinés et déclarés inopérants.

Présenter la solution minimale retenue à l'utilisateur et demander sa validation.

---

### 📦 Phase 5 : Livrable, Capitalisation & Routage d'Actions

Une fois la solution validée dans le chat :

1. **Génération de la Note de Résolution :**
   - Créer le fichier `0-Inbox/Resolution-[Nom-du-Probleme].md` en appliquant strictement `PATH_SYSTEM/templates/Template-Resolution-Probleme.md`.
   - Remplir le frontmatter YAML (`category: "resolution"`, `status: "#new"`).
   - Documenter la synthèse, la qualification, les étapes des 5 Pourquoi, le volet émotionnel (si activé) et le plan d'action.

2. **Routage des Actions Concrètes :**
   - **Cas A (Action liée à un Projet `P-`) :** Proposer d'insérer l'action `- [ ]` directement dans la section des prochaines étapes du projet cible (`1-Projects/P-[Nom].md`).
   - **Cas B (Action volante du quotidien) :** Proposer l'injection synchrone dans Todoist via le serveur MCP `@doist/todoist-mcp` (outil `add-tasks`). Si le MCP n'est pas disponible, injecter l'action dans le buffer `0-Inbox/Emails-Actions-Todo.md`.

3. **Journalisation :**
   - Inscrire une seule ligne dans `_Arca-BrainOS/log.md` :
     `[AAAA-MM-JJ HH:mm] - Action IA (Résolution) : Problème déconstruit et consigné dans [[Resolution-[Nom]]]`

---

## 🚫 Règles de Gouvernance & Anti-Chatter
1. **Zéro Écriture Prématurée :** Aucun fichier `.md` ne doit être créé dans l'Inbox tant que l'ensemble du cheminement socratique (Phases 1 à 4) n'a pas abouti.
2. **Bannissement du Tiret Cadratin :** Remplacer systématiquement par des deux-points (`:`), des virgules (`,`), des points (`.`) ou des parenthèses `()`.
3. **Sobriété Cognitive :** L'agent challenge vigoureusement toute tentative de l'utilisateur de recourir à un script ou un outil logiciel dès le départ.
