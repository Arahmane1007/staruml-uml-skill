# Diagramme de séquence

Répond à : *dans quel ordre les objets s'échangent-ils des messages pour réaliser un scénario ?* C'est le temps qui structure le diagramme : il s'écoule **de haut en bas**.

## Éléments

### Ligne de vie (lifeline)
Un participant : rectangle en haut, ligne pointillée verticale descendant en dessous. Le format du nom : `nom : Type` (ex. `: ServiceReservation`, ou `r : Reservation`). Souvent on nomme par le type seul si l'instance précise n'importe pas.
- Un acteur peut être une ligne de vie (l'initiateur humain).
- Ne mets que les participants qui échangent réellement des messages dans **ce** scénario.

### Barre d'activation (execution occurrence)
Rectangle fin posé sur la ligne de vie : la période pendant laquelle le participant **exécute** quelque chose (a la main). S'ouvre à la réception d'un message, se ferme au retour. En mode strict, chaque traitement porte sa barre — c'est ce qui rend lisible qui travaille à chaque instant.

## Messages

### Synchrone — `———▶` (flèche pleine)
L'émetteur **attend** la fin du traitement avant de continuer. C'est un appel de méthode classique. Ouvre une barre d'activation chez le récepteur.

### Retour — `- - ->` (flèche ouverte pointillée)
La réponse au message synchrone. Facultatif visuellement si évident, mais **recommandé en strict** pour marquer la fin de l'activation et la valeur renvoyée.

### Asynchrone — `———▷` (flèche ouverte, pleine ligne)
L'émetteur **n'attend pas** : il envoie et continue. Typique d'un événement, d'une mise en file, d'une notification. Ne pas confondre la pointe (ouverte = async) avec le synchrone (pleine).

### Création — `- -▷` vers le rectangle du participant créé
Le message qui instancie un participant : sa ligne de vie **commence plus bas**, au niveau du message de création (`«create»`).

### Destruction — croix `✕` en bas de la ligne de vie
Le participant cesse d'exister (`«destroy»`). Sa ligne de vie s'arrête sur la croix.

### Message réflexif
Flèche qui repart vers la même ligne de vie : le participant s'appelle lui-même (méthode privée). Empile une barre d'activation sur la barre courante.

## Fragments combinés — la structure de contrôle
Cadre rectangulaire avec une étiquette en haut à gauche. Les principaux :

| Étiquette | Sens |
|---|---|
| `alt` | alternative (if / else) — compartiments séparés par un trait, chacun gardé par une `[condition]` |
| `opt` | optionnel (if sans else) — s'exécute si la `[garde]` est vraie |
| `loop` | boucle — `loop [tant que condition]` ou `loop(min,max)` |
| `par` | parallèle — compartiments exécutés concurremment |
| `break` | rupture — interrompt le déroulement si la garde est vraie |
| `ref` | référence à une autre interaction (factorisation d'un sous-scénario) |
| `critical` | section critique, non interruptible |

Les **gardes** `[condition]` conditionnent l'entrée dans un compartiment. Sans garde, un `alt` ou `opt` n'a pas de sens.

## Bonnes pratiques
- **Un scénario par diagramme.** Le nominal d'abord. Les cas d'erreur → un `alt` ou un diagramme séparé, pas un empilement illisible.
- **Ordre vertical = ordre temporel.** Ne croise pas les messages dans le temps : un message plus bas se produit après un message plus haut. C'est une contrainte, pas une préférence.
- **Les participants doivent exister dans le modèle statique.** Une ligne de vie `: ServicePaiement` suppose une classe `ServicePaiement`. Un diagramme de séquence cohérent avec le diagramme de classes, sinon l'un des deux ment.
- **Nomme les messages comme des opérations réelles** de la classe réceptrice : `verifierDisponibilite(trajet)`, pas « vérifie si dispo ». Le message synchrone = un appel de méthode qui doit exister côté récepteur.

## Erreurs fréquentes
- Pointe de flèche fausse : synchrone (pleine) vs asynchrone (ouverte) vs retour (pointillée). Trois notations distinctes, souvent confondues.
- Barres d'activation absentes → on ne sait plus qui a la main.
- Messages dont le nom ne correspond à aucune opération de la classe réceptrice.
- `alt`/`opt` sans garde `[condition]`.
- Retours de message manquants là où une valeur est manifestement utilisée ensuite.
- Ligne de vie créée mais qui commence en haut du diagramme (une création doit démarrer au message `«create»`).
- Scénario nominal et exceptions mélangés sans fragment.

## Matérialisation StarUML
Avec StarUML 8, passe par `generate_diagram`, puis `execute_script` pour les retouches (voir `staruml-tooling.md`). Avec StarUML 6 ou 7, le serveur `staruml-seq` **supporte l'import Mermaid** (`sequenceDiagram`) — voie rapide pour un scénario simple. Pour les fragments combinés (`alt`/`opt`/`loop`) et un contrôle fin, utilise les outils CRUD : `seq_create_lifeline`, `seq_create_message`, `seq_create_combined_fragment`, `seq_create_operand`. Mermaid rend mal les fragments imbriqués — au-delà d'un `alt` simple, passe au CRUD. Voir `staruml-tooling.md`.
