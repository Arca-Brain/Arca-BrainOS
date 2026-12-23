# 🛡️ Socle de Gouvernance Agentique (Modèle Générique)

> *Modèle neutre destiné à être copié et personnalisé en `_Arca-BrainOS/governance.md` (scellé par [[ADR-016-Socle-Gouvernance-et-Skill-arca-briefing]]).*
> *Définit la politique de confidentialité (`standard` vs `sovereign`), la membrane d'autonomie des agents proactifs et la mémoire anti-répétition des briefs.*

---

## 1. Constitution Courte de Délégation (Membrane Commune)

Tout agent opérant sur le coffre (en mode réactif ou proactif) applique sans exception ces 5 principes :
1. **Règle d'Or Anti-Bruit :** Une initiative proactive d'un agent ne devient jamais une demande ou une boucle ouverte pour l'utilisateur. En cas de blocage ou de doute en mode autonome, l'agent s'arrête et le consigne silencieusement sans interrompre.
2. **Zéro Action Irréversible ou Externe :** Aucun message envoyé à un tiers, aucun mouvement financier et aucune suppression définitive de note humaine sans accord explicite.
3. **Sas Unique de Sortie Proactif :** Aucun agent proactif ne crée de tâches directement dans les projets `P-` ni n'envoie de notifications intempestives. Les propositions convergent vers `0-Inbox/Brief-Arca-Semaine.md` pour revue choisie par l'utilisateur.
4. **Règle de Silence :** Si une section ou un domaine n'a rien de neuf à signaler, l'agent se tait (section omise). Un item explicitement ignoré en revue ne revient pas avant 30 jours sans fait nouveau.
5. **Préservation des Notes Humaines :** Aucune réécriture des sources brutes ni du style personnel de l'utilisateur (conformément à [[ADR-005-Cloisonnement-Sanctuarise-Zone-IA]]).

---

## 2. Politique de Confidentialité, Sources & Règle d'Héritage Projets

### Sources de Données du Vault (Pointeurs Optionnels)
- **`ephemeride_source` :** `""` *(Optionnel : chemin vers une note d'anniversaires/dates clés dans `2-Ressources/Notes/`, avec son Domaine parent pour l'héritage de confidentialité)*

### Niveaux YAML (`confidentiality:`)
- **`standard` :** Tout runner habituel est autorisé (ex : Antigravity / Gemini, Claude Code, OpenCode, etc.).
- **`sovereign` :** Exécution autorisée **exclusivement** sur un moteur souverain Zero Data Retention (ex : Scaleway ZDR) ou en inférence 100 % locale (ex : Ollama). Refus mécanique sur tout runner non-ZDR (mode dégradé sûr avec bandeau d'avertissement).

### Règle de Résolution pour un Projet (`1-Projects/P-*.md`)
1. **Surcharge explicite prioritaire :** Si le frontmatter du projet `P-` contient sa propre clé `confidentiality:` (ou `proactive:`), cette valeur fait foi.
2. **Héritage automatique (Principe du plus strict) :** Sinon, le projet hérite de ses Domaines parents (`areas:`). Si au moins un Domaine parent est `sovereign`, le projet est résolu en `sovereign`. Si au moins un Domaine parent est `proactive: false`, le projet est résolu en `proactive: false`.
3. **Rétrocompatibilité :** Tout Domaine sans clé explicite est résolu par défaut en `standard` et `proactive: true`.

---

## 3. Matrice des Domaines & Mini-Mandats (À personnaliser)

| Domaine (`3-Domaines-de-vie/`) | Confidentialité | Proactif | Ce qui est confié (Autonomie préparatoire) | Ce que l'utilisateur garde (avec sa raison) |
| :--- | :---: | :---: | :--- | :--- |
| **[[Travail]]** | `standard` | `true` | Rappels de rituels annuels et veille méthodologique publique. | Communications externes, décisions de carrière et confidentialité employeur. |
| **[[Apprendre]]** | `standard` | `true` | Rituels saisonniers, suggestions de réveil `_Incubation/` et capitalisation MOC. | Choix final des lectures et arbitrages d'attention. |
| **[[Sante]]** | `sovereign` | `true` | Rappel des jalons saisonniers et bilans préventifs (sous moteur ZDR/local). | Décisions médicales, rendez-vous et données cliniques sensibles. |
| **[[Finances]]** | `sovereign` | `true` | Rappels d'échéances fiscales et préparation de revue (sous moteur ZDR/local). | 100 % des virements, achats et arbitrages financiers (risque irréversible). |
| **[[Journal-Intime]]** | `sovereign` | `false` | **Aucune initiative proactive.** Exécution strictement réactive et sous ZDR/local. | Espace intime sanctuarisé (préservation de la vie privée). |

---

## 4. Registre Anti-Répétition (Items Ignorés en Revue, TTL 30 jours)

*Format : `- YYYY-MM-DD | [Type: saison/anniv/incubation/dormant] | [Identifiant ou [[Note]]] | Ignorer jusqu'au YYYY-MM-DD | [Motif bref]`*

*(Registre vide : aucun item ignoré en cours.)*
