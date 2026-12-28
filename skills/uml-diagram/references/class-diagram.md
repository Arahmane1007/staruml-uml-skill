# Diagramme de classes

Répond à : *quelle est la structure statique du système — quelles entités, quels attributs, quels liens ?*

## Éléments

### Classe
Rectangle à trois compartiments : nom / attributs / opérations. Nom au **singulier**, en PascalCase (`TrajetPartage`). Les compartiments attributs et opérations peuvent être masqués si vides ou hors sujet — mais jamais le nom.

### Visibilité (préfixe obligatoire en mode strict)
| Symbole | Sens | Portée |
|---|---|---|
| `+` | public | visible de partout |
| `-` | privé | classe seule |
| `#` | protégé | classe + sous-classes |
| `~` | package | même paquetage |

En strict, **chaque** membre porte sa visibilité. En pragmatique, on peut se limiter à distinguer public du reste.

### Attribut
Forme complète : `visibilité nom : Type [multiplicité] = valeurParDéfaut`
Exemple : `- places : int [1] = 4`
- Souligné = **statique** (de classe, pas d'instance).
- La multiplicité `[0..1]`, `[*]` sur un attribut exprime une collection ou un optionnel.

### Opération
Forme : `visibilité nom(param : Type, …) : TypeRetour`
- Soulignée = statique. C'est ainsi qu'on note une méthode de fabrique : `+ create(method : String) : HashCracker` **soulignée**.
- Nom en *italique* = **abstraite** (voir classe abstraite).

### Classe abstraite
Nom en *italique*, ou stéréotype `«abstract»`. Contient au moins une opération abstraite (italique). Ne s'instancie pas directement.

### Interface
Stéréotype `«interface»`, ou notation « lollipop » (cercle). N'a que des opérations, pas d'état. Une classe qui l'implémente s'y relie par une **réalisation**.

### Énumération
Stéréotype `«enumeration»`, compartiment listant les littéraux (`EN_ATTENTE`, `CONFIRME`, `ANNULE`).

## Relations — la partie où tout se joue

Le choix de la relation est la première source d'erreur. Ordre de la plus faible à la plus forte :

### Dépendance — `- - ->` (trait pointillé, flèche ouverte)
« utilise temporairement ». La classe A dépend de B si un changement de B peut casser A, sans que A détienne B. Typique : B apparaît en paramètre ou en type de retour d'une méthode de A. C'est la relation d'une **fabrique** vers les produits qu'elle instancie.

### Association — `———` (trait plein)
Lien structurel durable : A « connaît » B, garde une référence. **La multiplicité est obligatoire aux deux bouts en mode strict.**
- Peut porter un nom (verbe : `réserve`) et un sens de lecture (▸).
- Peut porter des rôles aux extrémités (`+conducteur`, `+passagers`).
- **Navigabilité** : une flèche ouverte indique que seul ce côté est accessible depuis l'autre. Pas de flèche = navigabilité non spécifiée (à éviter en strict : soit bidirectionnelle assumée, soit fléchée).

### Agrégation — `◇———` (losange creux côté conteneur)
« a un », mais les parties **survivent** au tout. Une `Équipe` agrège des `Joueur` : dissoudre l'équipe ne détruit pas les joueurs. Le losange est côté conteneur.

### Composition — `◆———` (losange plein côté conteneur)
« est composé de », cycle de vie **lié** : détruire le tout détruit les parties. Une `Commande` compose ses `LigneCommande` : pas de ligne sans commande. Multiplicité côté conteneur = `1` (une partie appartient à un seul tout).

> Piège classique : mettre une composition là où une agrégation suffit. Demande-toi : « si je détruis le conteneur, la partie a-t-elle encore un sens ? » Oui → agrégation. Non → composition.

### Héritage / Généralisation — `———▷` (trait plein, triangle creux vers le parent)
« est un ». Le sous-type est une spécialisation du sur-type. Relation la plus forte sémantiquement : le fils hérite de tout le parent. Ne l'utilise que si la substitution tient (principe de Liskov) : partout où le parent est attendu, le fils doit convenir.

### Réalisation — `- - ->▷` (trait pointillé, triangle creux)
Une classe **implémente** une interface. C'est le lien classe concrète → `«interface»`.

## Multiplicités
| Notation | Sens |
|---|---|
| `1` | exactement un |
| `0..1` | optionnel |
| `*` ou `0..*` | plusieurs, éventuellement zéro |
| `1..*` | au moins un |
| `n..m` | entre n et m |

Ne **jamais** laisser vide en mode strict : une association sans multiplicité est incomplète. Le côté qu'on oublie le plus est celui du « 1 » implicite — écris-le quand même.

## Classe d'association
Quand une association porte elle-même des données (une `Inscription` entre `Étudiant` et `Cours`, avec une date et une note), modélise une **classe d'association** : classe reliée à l'association par un trait pointillé. Ne la remplace pas par une classe intermédiaire ordinaire sans raison — c'est moins précis.

## Erreurs fréquentes (à vérifier avant de rendre)
- Multiplicités absentes (strict).
- Composition employée à la place d'agrégation (ou l'inverse).
- Héritage utilisé pour « a un » au lieu de « est un » (ex. `Voiture` hérite de `Moteur` : faux, une voiture *a* un moteur → composition).
- Interface reliée par un héritage plein au lieu d'une réalisation pointillée.
- Méthode de fabrique non soulignée alors qu'elle est statique.
- Classe nommée au pluriel.
- Getters/setters encombrant le diagramme en mode pragmatique (à masquer).
- Attribut qui devrait être une association (si le type est une autre classe du diagramme, préfère souvent une association explicite à un simple attribut typé).

## Correspondance Mermaid → UML (pour l'import StarUML)
- `<|--` : généralisation (héritage)
- `<|..` : réalisation
- `*--` : composition
- `o--` : agrégation
- `-->` : association navigable
- `..>` : dépendance
- `--` : association simple

Suffixe `$` sur un membre Mermaid = statique (souligné). `<<interface>>` / `<<abstract>>` = stéréotypes.
