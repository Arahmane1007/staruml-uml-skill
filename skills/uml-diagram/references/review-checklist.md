# Checklist de revue

À appliquer en **mode revue** (relire un diagramme fourni) et en **auto-révision** (avant de rendre un diagramme qu'on vient de produire — l'étape qu'on saute et qu'on regrette).

Restitue toujours en trois niveaux : **Erreurs** (non conforme, à corriger) / **Avertissements** (conforme mais discutable) / **Suggestions** (lisibilité). Pour chaque point : *où*, *pourquoi*, *comment corriger*.

## Transversal (tout diagramme)
- [ ] Le diagramme répond à **une** question claire ? (sinon : le scinder)
- [ ] Niveau d'abstraction homogène ? (pas de `Utilisateur` à côté de `BoutonRouge`)
- [ ] Nommage cohérent et correct selon le type (voir ci-dessous) ?
- [ ] Éléments orphelins (rien ne s'y connecte) — justifiés ou oubli ?
- [ ] Rien de modélisé qui n'a pas été décrit / demandé ? (invention = danger)
- [ ] En mode strict : la notation est-elle littéralement conforme UML 2.5 ?

## Classes
- [ ] Multiplicités présentes aux **deux** bouts de chaque association (strict) ?
- [ ] Bon choix agrégation ◇ vs composition ◆ ? (test : détruire le tout détruit-il la partie ?)
- [ ] Héritage réservé au « est un » ? (pas de « a un » déguisé en héritage)
- [ ] Interfaces reliées par réalisation pointillée, pas héritage plein ?
- [ ] Visibilités (`+ - # ~`) présentes (strict) ?
- [ ] Méthodes statiques (fabrique) soulignées ?
- [ ] Classes au singulier ?
- [ ] Un attribut typé par une autre classe du diagramme — ne devrait-il pas être une association explicite ?
- [ ] Pragmatique : getters/setters et bruit masqués ?

## Cas d'utilisation
- [ ] Sens des flèches `«include»` (vers l'inclus) et `«extend»` (vers le cas de base) **corrects** ? (erreur n°1)
- [ ] Cas = service à valeur, verbe à l'infinitif — pas une étape technique ni un clic ?
- [ ] Acteurs = rôles, hors de la frontière ?
- [ ] Frontière du système présente ?
- [ ] Pas de relation directe acteur–acteur (hors généralisation) ni cas–cas (hors include/extend/généralisation) ?
- [ ] `«include»`/`«extend»` pas sur-utilisés au point de faire de la décomposition fonctionnelle ?

## Séquence
- [ ] Pointes de flèches correctes : synchrone (pleine) / asynchrone (ouverte) / retour (pointillée) ?
- [ ] Barres d'activation présentes ?
- [ ] Chaque message = une opération réelle de la classe réceptrice ?
- [ ] `alt`/`opt`/`loop` avec gardes `[condition]` ?
- [ ] Ordre vertical = ordre temporel, sans croisement incohérent ?
- [ ] Participants cohérents avec le diagramme de classes ?
- [ ] Un seul scénario (nominal), exceptions dans un fragment ou à part ?

## États-transitions
- [ ] États nommés par des situations (`Confirmee`), pas des actions ?
- [ ] Un seul état initial ? États finaux présents si pertinent ?
- [ ] Transitions étiquetées `déclencheur [garde] / action` ?
- [ ] Ne modélise qu'**un** objet, pas un processus global ?

## Activité
- [ ] Décisions (losange) avec gardes sur les sorties ?
- [ ] Chaque fork a son join ?
- [ ] Décision (exclusif) vs fork (parallèle) bien distingués ?
- [ ] Actions en verbes ?
- [ ] Couloirs si le « qui fait quoi » compte ?

## ERD
- [ ] Cardinalités des deux côtés de chaque relation ?
- [ ] Clés primaires et étrangères identifiées ?
- [ ] Relations N–N résolues par une table d'association ?
- [ ] Entités au singulier ?
- [ ] Anomalies de normalisation visibles (attribut multivalué, dépendance transitive) ?

## Ton de la revue
Sois franc. Un diagramme faible validé « pour être gentil » se paie en soutenance. Signale le problème réel, mais accompagne toujours d'une correction concrète — un reproche sans solution n'aide personne. Distingue ce qui est objectivement faux (Erreur) de ce qui est un choix défendable mais perfectible (Avertissement/Suggestion) : ne présente pas une préférence comme une règle.
