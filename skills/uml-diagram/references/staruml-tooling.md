# Outillage StarUML (MCP)

Comment matérialiser et exporter réellement les diagrammes. **Toutes les voies ne marchent pas pour tous les types** — c'est la source d'échec la plus fréquente. Lis la matrice avant de promettre un résultat.

## Prérequis à vérifier
StarUML doit être **ouvert** avec un projet actif. Ensuite, regarde quels outils MCP sont chargés : ils disent sur quelle voie tu es.

| Outils disponibles | Voie | Section à suivre |
|---|---|---|
| `execute_script` (serveur officiel 0.3) | **StarUML 8** (8.1 ou plus) | « Voie StarUML 8 » |
| `class_*`, `usecase_*`, `seq_*` (serveurs communautaires) | **StarUML 6 ou 7** | Matrice et « Voie CRUD » |

- **StarUML 8** : l'API intégrée écoute sur le port `58321`. Au premier appel, StarUML affiche une demande d'accès : l'utilisateur doit cliquer sur **Allow**.
- **StarUML 6 ou 7** : l'extension StarUML Controller 2.0.0 doit être lancée (`Tools > StarUML Controller > Start Server`, port `12345`), avec le même mot de passe que `STARUML_PASSWORD` dans la configuration MCP. Ne demande jamais ce mot de passe dans la conversation.
- **StarUML 6** : le serveur officiel n'est pas disponible. États, activité et ERD se font alors à la main ; dis-le à l'utilisateur.

## Voie StarUML 8

> Expérimentale : cette voie suit la documentation officielle, mais n'a pas encore été validée de bout en bout avec ce skill. Vérifie chaque résultat.

- **Classes, séquence, états, ERD** : `generate_diagram` avec du Mermaid.
- **Activité** : `generate_diagram` avec un `flowchart` (approximation, à annoncer à l'utilisateur).
- **Cas d'utilisation, fragments imbriqués, retouches** : `execute_script`, qui exécute du JavaScript avec la [Scripting API](https://docs.staruml.io/developing-extensions/scripting-api/) de StarUML.

Règles pour `execute_script` :
1. Lis avant d'écrire : `app.repository.select("@UMLClass").map((c) => c.name)`.
2. Modifie uniquement par `app.factory` ou `app.engine`, pour que l'utilisateur puisse annuler (`Edit > Undo`).
3. Avance par petits scripts : éléments d'abord, relations ensuite. En cas d'erreur, relis l'état du modèle avant de relancer, sinon tu crées des doublons.
4. Ni `require()`, ni accès aux fichiers, ni `await` au premier niveau.

Après chaque création, regarde le résultat avec `get_diagram_image_by_id` (l'identifiant vient de `get_all_diagrams_info`). Cet outil renvoie un PNG ; pour un SVG ou un PDF, l'utilisateur exporte depuis le menu de StarUML.

## Matrice de capacités (StarUML 6 ou 7)

| Type | Import Mermaid | CRUD élément par élément | Voie recommandée |
|---|---|---|---|
| **Classes** | ✅ `staruml-class:mermaid_import` | ✅ complet (`class_create_*`) | Mermaid pour créer vite, CRUD pour retoucher |
| **Séquence** | ✅ `staruml-seq:mermaid_import` (scénario simple) | ✅ complet (`seq_create_*`) | Mermaid si pas de fragment ; CRUD dès qu'il y a `alt`/`opt`/`loop` imbriqués |
| **Cas d'utilisation** | ⚠️ peu fiable (Mermaid gère mal include/extend) | ✅ complet (`usecase_create_*`) | **CRUD** — construis acteurs, cas, frontière, puis relations |
| **États** | ❌ pas de serveur dédié | ❌ | `staruml-mcp-server:generate_diagram` avec `stateDiagram` Mermaid, ou manuel |
| **Activité** | ❌ pas de serveur dédié | ❌ | `flowchart` Mermaid via serveur officiel (approximation), ou manuel |
| **ERD** | ✅ via `staruml-mcp-server:generate_diagram` (`erDiagram`) | ❌ pas de CRUD ER | Mermaid officiel ; retouches à la main |

> Règle : si la ligne dit « manuel » ou « approximation », **préviens l'utilisateur** que le rendu peut demander un ajustement dans StarUML, avant de lancer. Ne présente pas un résultat approximatif comme conforme.

## Les deux familles de serveurs (StarUML 6 ou 7)

- **`staruml-mcp-server`** (officiel) : `generate_diagram(code)` — génère un diagramme entier d'un coup depuis du Mermaid. Rapide, pratique pour un premier jet, couvre le plus de types (classDiagram, sequenceDiagram, flowchart, erDiagram, stateDiagram, mindmap, requirementDiagram). Aucun contrôle fin ensuite.
- **`staruml-class` / `-usecase` / `-seq`** (communautaires) : import Mermaid **plus** un CRUD complet (créer/lire/modifier/supprimer chaque élément et relation, positionner les vues, exporter). C'est la voie du travail itératif.

Les deux cohabitent. Choisis selon que tu veux « tout d'un coup » (officiel) ou « ajuster ensuite » (communautaire).

## Voie CRUD — ordre de construction (StarUML 6 ou 7)

Toujours **éléments d'abord, relations ensuite** (une relation référence des éléments existants).

**Classes :** `class_create_diagram` → `class_create_class` / `class_create_interface` / `class_create_enumeration` → attributs/opérations (`class_create_class_attribute`, `class_create_class_operation`) → relations (`class_create_generalization`, `class_create_interface_realization`, `class_create_association`, `class_create_dependency`).

**Cas d'utilisation :** `usecase_create_diagram` → `usecase_create_subject` (frontière) → `usecase_create_actor` → `usecase_create_use_case` → `usecase_create_association` (acteur–cas) → `usecase_create_include` / `usecase_create_extend` / `usecase_create_generalization`.

**Séquence :** `seq_create_interaction` → `seq_create_diagram` → `seq_create_lifeline` → `seq_create_message` → `seq_create_combined_fragment` → `seq_create_operand` (branches du fragment).

Après création, `diagram_layout` applique une mise en page automatique (utile, mais vérifie le rendu — l'auto-layout croise parfois des relations).

## Import Mermaid — bon usage
Passe le code Mermaid **complet** dans le paramètre `code`. Le serveur crée le diagramme dans le projet ouvert. Rappel des correspondances de flèches côté classes dans `class-diagram.md`. Après import, ouvre le diagramme dans StarUML et vérifie visuellement : l'import ne garantit ni la disposition ni parfois le type exact de certaines relations.

## Export vers image / rapport (StarUML 6 ou 7)
- **Un diagramme** : `diagram_export(id, path, format)` — récupère l'`id` via `*_list_diagrams` ou `diagram_list`.
- **Tous** : `project_export_all(path, format)`.
- Formats : `png`, `svg`, `jpeg`, `pdf`.
- **SVG** de préférence pour un document imprimé (vectoriel, net) ; **PNG** si le format cible ne gère pas le SVG.
- `path` = chemin **absolu** de sortie.
- Enchaîne ensuite avec le skill de rédaction de rapport pour l'insertion et la légende numérotée.

## Diagnostic rapide
| Symptôme | Cause probable |
|---|---|
| Erreur de connexion sur un appel CRUD (StarUML 6 ou 7) | Controller non démarré dans StarUML, ou mauvais port |
| Erreur 401 ou mot de passe manquant (StarUML 6 ou 7) | `STARUML_PASSWORD` absent ou différent de celui du Controller |
| Erreur de connexion (StarUML 8) | API désactivée : `Preferences > API Server > Run on Start`, puis redémarrer StarUML |
| Accès refusé (StarUML 8) | L'utilisateur n'a pas cliqué sur **Allow** dans StarUML |
| Import Mermaid « réussi » mais diagramme absent | Pas de projet ouvert, ou diagramme créé hors de la vue courante |
| Include/extend faux après import Mermaid | Limite Mermaid pour les cas d'usage → refais en CRUD |
| Relations croisées / illisibles | Lance `diagram_layout`, puis ajuste les vues à la main |
