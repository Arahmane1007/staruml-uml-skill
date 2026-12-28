---
name: uml-diagram
description: Crée et révise des diagrammes UML rigoureux (classes, cas d'utilisation, séquence, états, activité, ERD) et les matérialise dans StarUML via MCP, puis les exporte en image pour insertion dans un rapport. Utilise ce skill dès que l'utilisateur décrit un système à modéliser, mentionne UML, StarUML, un diagramme de classes / cas d'utilisation / séquence / états / activité / entités-associations, demande de "modéliser", "concevoir le modèle", "faire le diagramme de", ou demande une relecture / correction / critique d'un diagramme ou d'un code Mermaid existant — même s'il ne dit pas explicitement "UML". Se déclenche aussi quand l'utilisateur fournit du code Mermaid à transformer en diagramme StarUML, ou veut vérifier la conformité d'un modèle au formalisme UML avant une soutenance.
---

# UML Diagram

Modéliser en UML, c'est traduire une intention métier en un modèle **non ambigu**. La plupart des diagrammes ratés ne le sont pas par manque de contenu, mais parce qu'ils mélangent les niveaux d'abstraction, oublient les multiplicités, ou utilisent un stéréotype à la place d'un autre. Ce skill sert à produire des diagrammes qui tiennent devant un correcteur exigeant — et à repérer ces erreurs dans un modèle existant.

## Deux modes

Identifie d'abord lequel s'applique :

| Mode | Déclencheur | Sortie |
|---|---|---|
| **Génération** | « Fais-moi le diagramme de… », une description de système | Diagramme créé dans StarUML |
| **Revue** | « Vérifie / corrige / critique ce diagramme », un `.mdj` ou du Mermaid fourni | Rapport de non-conformités priorisé |

En cas d'ambiguïté, demande. Ne devine pas : générer alors qu'on attendait une relecture fait perdre le travail existant.

## Le choix du niveau de rigueur

Deux registres, à trancher **avant** de produire :

- **Strict** — conformité UML 2.5 littérale. Multiplicités partout, visibilités explicites, stéréotypes normalisés, pas de raccourci de notation. C'est le registre par défaut pour un livrable académique (rapport, soutenance, mémoire) où un correcteur cherche les écarts au standard.
- **Pragmatique** — la lisibilité prime. On omet ce qui n'apporte rien (multiplicités évidentes, getters/setters, types triviaux), on privilégie un diagramme qu'un développeur lit en 10 secondes. Registre par défaut pour de la documentation technique ou une discussion d'architecture.

Si le contexte ne tranche pas, demande — et propose « strict » dès qu'un mot comme *rapport*, *soutenance*, *mémoire*, *évaluation*, *professeur*, *rendu* apparaît.

La différence est réelle, pas cosmétique : en strict, une association sans multiplicité est une **erreur** ; en pragmatique, c'est un choix acceptable.

## Workflow de génération

1. **Clarifier le périmètre.** Quel est le système modélisé, et où s'arrête-t-il ? Un diagramme sans frontière explicite dérive toujours.
2. **Choisir le type de diagramme.** Si l'utilisateur ne l'a pas dit, déduis-le de l'intention — voir la table ci-dessous.
3. **Lire la référence du type concerné** dans `references/` avant de produire quoi que ce soit. Le formalisme y est détaillé ; ne travaille pas de mémoire.
4. **Construire le modèle** — d'abord en texte (liste des éléments et relations), montré à l'utilisateur pour validation si le modèle est non trivial (> 5 éléments).
5. **Matérialiser dans StarUML** via la bonne voie MCP — voir `references/staruml-tooling.md`, qui contient la matrice de capacités. Toutes les voies ne marchent pas pour tous les types.
6. **Auto-réviser** avec `references/review-checklist.md` avant de rendre la main. C'est l'étape que l'on saute et qu'on regrette.
7. **Exporter** si le diagramme doit rejoindre un document.

### Quel type pour quelle intention

| L'utilisateur veut exprimer | Type |
|---|---|
| La structure statique, les entités et leurs liens | Classes |
| Ce que le système offre, vu de l'extérieur | Cas d'utilisation |
| L'enchaînement temporel d'une interaction | Séquence |
| Le cycle de vie d'un objet qui change d'état | États-transitions |
| Un processus, un flux d'activités, des branches | Activité |
| Un schéma de base de données | ERD |

Si la description mêle plusieurs intentions (fréquent), **ne les entasse pas dans un seul diagramme**. Propose la découpe.

## Workflow de revue

1. Lire le modèle — depuis StarUML (outils `*_list_*` / `*_get_*`) ou depuis le Mermaid / `.mdj` fourni.
2. Appliquer `references/review-checklist.md`, qui liste les erreurs par fréquence décroissante.
3. Restituer en **trois niveaux**, jamais en vrac :
   - **Erreurs** — non conforme au formalisme, à corriger
   - **Avertissements** — conforme mais discutable (choix de modélisation faible)
   - **Suggestions** — améliorations de lisibilité
4. Pour chaque point : où, pourquoi c'est un problème, comment corriger. Un reproche sans correction proposée ne sert à rien.
5. Proposer d'appliquer les corrections (les outils CRUD permettent la retouche fine, sans tout regénérer).

Sois franc dans les revues. Valider un diagramme faible pour faire plaisir n'aide personne face à un jury.

## Fichiers de référence

Lis le fichier correspondant **avant** de produire ou de réviser. Ne travaille pas de mémoire : le détail du formalisme est là.

| Fichier | Quand le lire |
|---|---|
| `references/class-diagram.md` | Diagramme de classes |
| `references/usecase-diagram.md` | Diagramme de cas d'utilisation |
| `references/sequence-diagram.md` | Diagramme de séquence |
| `references/state-activity-erd.md` | États-transitions, activité, ERD |
| `references/review-checklist.md` | Toute revue + auto-révision avant rendu |
| `references/staruml-tooling.md` | Toute matérialisation ou export StarUML |

## Export vers un rapport

Quand le diagramme doit finir dans un document :

1. Exporter depuis StarUML — avec StarUML 8, `get_diagram_image_by_id` (PNG) ou le menu d'export ; avec StarUML 6 ou 7, `diagram_export` (un diagramme) ou `project_export_all` (tous), formats `png` / `svg` / `jpeg` / `pdf`.
2. Privilégier **SVG** si le document le supporte (vectoriel, net à l'impression), **PNG** sinon.
3. Enchaîner avec le skill de rédaction du rapport pour l'insertion et la légende.

Détails et pièges dans `references/staruml-tooling.md`.

## Principes qui traversent tous les types

**Un diagramme répond à une question.** Avant de le produire, sache laquelle. S'il en couvre trois, il en faut trois.

**Le nommage porte la moitié du sens.** Classes au singulier (`Trajet`, pas `Trajets`). Cas d'utilisation en verbe à l'infinitif (`Réserver un trajet`). Acteurs en rôle (`Conducteur`), jamais en personne ou en système générique (`Utilisateur` est souvent un aveu de flou : qui, exactement ?).

**L'abstraction doit être homogène.** Une classe `Utilisateur` et une classe `BoutonValiderRouge` dans le même diagramme, c'est un mélange de niveaux — signal que la découpe est à revoir.

**Ne modélise pas ce que tu ignores.** Si l'utilisateur n'a pas dit si un trajet peut exister sans réservation, ne tranche pas en silence : pose la question, ou marque l'hypothèse explicitement. Un modèle qui invente est pire qu'un modèle incomplet.

**Ce qui n'est pas demandé n'est pas gratuit.** Ajouter dix classes « au cas où » dilue le message. Modélise ce qui a été décrit, propose le reste à part.
