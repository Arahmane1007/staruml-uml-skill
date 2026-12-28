# États-transitions, Activité, ERD

Trois types regroupés car moins fréquents que classes/cas d'usage/séquence, mais soumis au même exigence de formalisme.

---

## Diagramme d'états-transitions (state machine)

Répond à : *par quels états passe UN objet au cours de sa vie, et qu'est-ce qui le fait changer d'état ?* Modélise le cycle de vie d'**une seule** entité (une `Reservation`, une `Commande`), pas un processus global.

### Éléments
- **État initial** — disque plein noir. Un seul point d'entrée.
- **État** — rectangle à coins arrondis, nommé par un **adjectif ou participe** décrivant une situation stable : `EnAttente`, `Confirmee`, `Annulee`. Peut contenir des activités internes : `entry / …`, `exit / …`, `do / …`.
- **État final** — disque cerclé (œil de bœuf). Peut y en avoir plusieurs.
- **Transition** — flèche pleine d'un état à l'autre, étiquetée : `déclencheur [garde] / action`.
  - *déclencheur* : l'événement qui provoque le changement (`confirmerPaiement`).
  - *[garde]* : condition booléenne optionnelle qui doit être vraie.
  - */action* : effet optionnel exécuté pendant la transition.

### Constructs avancés
- **État composite** — état contenant des sous-états (décomposition).
- **Historique** (`H`) — reprend au dernier sous-état actif.
- **Pseudo-états** : choix (losange, branchement conditionnel), jonction, fork/join (parallélisme).

### Erreurs fréquentes
- États nommés comme des actions (`Confirmer`) au lieu de situations (`Confirmee`).
- Transition sans déclencheur (sauf transition automatique après activité `do`).
- Absence d'état initial, ou plusieurs points d'entrée.
- Confusion avec le diagramme d'activité : ici on modélise les **états d'un objet**, pas un flux de tâches.

---

## Diagramme d'activité

Répond à : *comment se déroule un processus, étape par étape, avec ses décisions et ses parallélismes ?* Proche d'un organigramme, mais normalisé UML. Modélise un **flux de contrôle** (un processus métier, l'algorithme d'un cas d'utilisation).

### Éléments
- **Nœud initial** — disque plein.
- **Action / activité** — rectangle à coins arrondis, verbe : `Vérifier la disponibilité`.
- **Nœud de décision** — losange, une entrée, plusieurs sorties gardées `[oui]` / `[non]`.
- **Nœud de fusion** — losange, plusieurs entrées, une sortie (referme une décision).
- **Barre de synchronisation** (fork/join) — barre épaisse :
  - *fork* : une entrée, plusieurs sorties parallèles.
  - *join* : plusieurs entrées, attend toutes les branches avant de continuer.
- **Nœud final** — œil de bœuf (fin du flux) ou nœud de flot final (fin d'une branche seule).
- **Couloirs (swimlanes / partitions)** — colonnes attribuant chaque action à un responsable (acteur, service). Précieux pour montrer *qui fait quoi*.

### Erreurs fréquentes
- Décision (losange) sans gardes sur les sorties.
- Fork sans join correspondant (branches parallèles jamais resynchronisées).
- Confusion décision (choix exclusif) / fork (parallélisme réel) : un losange n'est pas une barre.
- Actions nommées comme des états au lieu de verbes d'action.

### Matérialisation StarUML
**Pas d'import Mermaid ni de serveur CRUD dédié** dans l'installation courante (les serveurs couvrent classe, cas d'usage, séquence). Deux voies : soit le serveur officiel `staruml-mcp-server:generate_diagram` avec un `flowchart` Mermaid (approximation — StarUML ne mappera pas parfaitement vers un vrai diagramme d'activité UML), soit construction manuelle dans StarUML. Préviens l'utilisateur de cette limite avant de promettre le résultat.

---

## Diagramme entités-associations (ERD)

Répond à : *quelle est la structure d'une base de données relationnelle ?* Attention : l'ERD n'est **pas** un diagramme UML au sens strict (il vient de Chen / Merise), mais StarUML le gère et Mermaid aussi.

### Éléments
- **Entité** — table : rectangle nommé au singulier (`Utilisateur`).
- **Attributs** — colonnes, avec type. Marquer la **clé primaire** (PK, souvent soulignée ou préfixée) et les **clés étrangères** (FK).
- **Association / relation** — lien entre entités, porteur d'une **cardinalité**.

### Cardinalités (notation « patte d'oie » / crow's foot)
- `||` : exactement un
- `o|` : zéro ou un
- `}|` : un ou plusieurs
- `}o` : zéro ou plusieurs

Une relation se lit des deux côtés : `Utilisateur ||--o{ Trajet` = un utilisateur publie zéro à plusieurs trajets, un trajet appartient à exactement un utilisateur.

### Normalisation (rappel utile en revue)
- **1NF** : valeurs atomiques, pas de groupe répétitif.
- **2NF** : 1NF + tout attribut non-clé dépend de **toute** la clé (pertinent si clé composite).
- **3NF** : 2NF + pas de dépendance transitive entre attributs non-clés.
En revue d'ERD, signale une table manifestement non normalisée (attribut multivalué, dépendance transitive évidente).

### Erreurs fréquentes
- Cardinalités absentes ou d'un seul côté.
- Relation N–N laissée telle quelle sans table d'association (en relationnel, un N–N se résout par une table de jonction).
- Clés étrangères non identifiées.
- Entité au pluriel.

### Matérialisation StarUML
Import Mermaid `erDiagram` via le serveur officiel `staruml-mcp-server:generate_diagram`. Pas de serveur CRUD ER dédié dans l'installation courante — les retouches fines se font à la main dans StarUML.
