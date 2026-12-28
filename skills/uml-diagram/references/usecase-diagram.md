# Diagramme de cas d'utilisation

Répond à : *que fait le système pour ses utilisateurs, vu de l'extérieur ?* C'est un diagramme **fonctionnel**, pas technique. Il ne montre ni écrans, ni classes, ni ordre d'exécution — seulement des services rendus.

## Éléments

### Acteur
Bonhomme-bâton. Un acteur est un **rôle** joué vis-à-vis du système, pas une personne ni un composant.
- Nom = rôle : `Conducteur`, `Passager`, `Administrateur`. Jamais « Jean », jamais « le site ».
- Un même individu peut jouer plusieurs rôles → plusieurs acteurs.
- **Acteur principal** (déclenche le cas, à gauche par convention) vs **acteur secondaire** (sollicité par le système, à droite : un service de paiement, un SMS gateway).
- Un système externe peut être un acteur (ex. `ServicePaiement`).

### Cas d'utilisation
Ellipse. Nom = **verbe à l'infinitif + complément** : `Réserver un trajet`, `Consulter l'historique`. 
- Décrit un service complet apportant une valeur observable à l'acteur.
- Pas une étape technique (`Ouvrir la connexion SQL` n'est pas un cas d'utilisation), pas un bout d'IHM (`Cliquer sur Valider` non plus).
- Test : « est-ce que l'acteur repart avec quelque chose d'utile une fois ce cas terminé ? » Si non, c'est trop fin.

### Sujet / frontière du système
Rectangle englobant les cas d'utilisation, portant le nom du système. Les acteurs sont **dehors**, les cas **dedans**. Cette frontière n'est pas décorative : elle définit ce qui est dans le périmètre.

## Relations

### Association acteur–cas — `———` (trait plein)
Relie un acteur à chaque cas qu'il peut déclencher ou auquel il participe. C'est la seule relation entre un acteur et un cas. Pas de flèche nécessaire (la communication va dans les deux sens).

### `«include»` — `- - ->` pointillé, flèche vers le cas inclus
Le cas de base **intègre toujours** le comportement du cas inclus : c'est obligatoire et systématique. Sert à **factoriser** un comportement commun à plusieurs cas.
- Sens de lecture : `Réserver un trajet` `- -«include»- ->` `S'authentifier`.
- Si A inclut B, exécuter A exécute **toujours** B.
- Usage type : plusieurs cas ont besoin de « S'authentifier » → on le sort en cas inclus.

### `«extend»` — `- - ->` pointillé, flèche vers le cas de base (étendu)
Le cas d'extension ajoute un comportement **optionnel ou conditionnel** au cas de base. Le cas de base est complet sans lui.
- Sens de lecture inversé par rapport à include : la flèche va **de l'extension vers le cas de base**.
- `Appliquer un code promo` `- -«extend»- ->` `Payer` : payer fonctionne sans code promo ; le code n'est appliqué que si présent.
- On peut préciser un **point d'extension** (l'endroit du cas de base où l'extension s'insère).

> Le sens des flèches include/extend est **inversé** entre les deux et c'est l'erreur n°1. Mémo : la flèche pointe toujours vers le cas dont on **dépend pour être complet**. Include → je dépends de l'inclus (flèche vers lui). Extend → l'extension dépend du cas de base (flèche vers le base).

### Généralisation d'acteurs — `———▷` triangle creux
Un acteur spécialisé hérite des cas d'un acteur général. `AdministrateurFinancier` spécialise `Administrateur` : il peut tout ce que peut un admin, plus ses cas propres. Même notation pour la généralisation entre cas d'utilisation (plus rare).

## Décider include vs extend
| Question | include | extend |
|---|---|---|
| Le comportement est-il toujours exécuté ? | oui | non |
| Le cas de base est-il complet sans ? | non | oui |
| Sert à… | factoriser du commun | ajouter de l'optionnel |
| La flèche pointe vers… | le cas inclus | le cas de base |

Si tu hésites, demande-toi si le scénario nominal (le cas qui se passe bien, sans exception) traverse ce comportement. Oui → include. Seulement dans un cas particulier → extend.

## Erreurs fréquentes
- Flèches include/extend inversées.
- Cas d'utilisation rédigés comme des étapes techniques ou des clics d'IHM.
- Acteur nommé par une personne ou par « Utilisateur » générique quand plusieurs rôles distincts existent.
- Abus de `«include»`/`«extend»` : un diagramme de cas d'usage n'est pas un organigramme de décomposition fonctionnelle. Si tu as des include à trois niveaux, tu fais probablement de la conception, pas de l'analyse des besoins.
- Acteurs oubliés à l'intérieur de la frontière (ils vont dehors).
- Relations directes entre deux acteurs (interdit) ou entre deux cas hors include/extend/généralisation.
- Frontière du système absente.

## Matérialisation StarUML
Avec StarUML 8, passe par `execute_script` (voir `staruml-tooling.md`). Avec StarUML 6 ou 7, le serveur `staruml-usecase` **ne dispose pas d'import Mermaid fiable pour ce type** (Mermaid gère mal include/extend). Construis élément par élément avec les outils CRUD : `usecase_create_actor`, `usecase_create_use_case`, `usecase_create_subject` (frontière), puis `usecase_create_association`, `usecase_create_include`, `usecase_create_extend`, `usecase_create_generalization`. Voir `staruml-tooling.md`.
