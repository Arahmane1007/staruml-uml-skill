# StarUML UML Skill

Demande un diagramme à ton agent IA, il le dessine dans [StarUML](https://staruml.io) en respectant les règles UML.

> « Fais le diagramme de cas d'utilisation d'une bibliothèque : un lecteur emprunte un livre, un bibliothécaire gère le catalogue. »

*English: a skill (written in French) that teaches AI agents to create and review rigorous UML diagrams in StarUML through existing MCP servers.*

## Comment ça marche

```
Toi ──▶ Agent IA ──▶ Serveur MCP ──▶ StarUML
           ▲
           └── Skill (les règles UML)
```

- Le **skill** dit à l'agent *comment bien modéliser*. C'est le contenu de ce dépôt.
- Le **serveur MCP** permet à l'agent *d'agir dans StarUML*. Ce dépôt utilise des serveurs existants et fournit leur configuration.

## Ce que le skill sait faire

| Diagramme | StarUML 8 | StarUML 6 et 7 |
|---|---|---|
| Classes | Mermaid, puis script | Mermaid ou élément par élément |
| Cas d'utilisation | Script (expérimental) | Élément par élément |
| Séquence | Mermaid, puis script | Mermaid ou élément par élément |
| États | Mermaid | Mermaid (version 7 seulement) |
| Activité | Approximation par flowchart | Approximation par flowchart (version 7 seulement) |
| Entités-associations (ERD) | Mermaid | Mermaid (version 7 seulement) |

Il sait aussi **relire** un diagramme existant et classer les problèmes en erreurs, avertissements et suggestions.

> **État : 0.1.0.** La voie StarUML 8 suit la documentation officielle, mais n'a pas encore été validée de bout en bout. Les retours sont bienvenus dans les issues.

## Installation

### 1. Installer le skill

**Claude Code** :

```
/plugin marketplace add Arahmane1007/staruml-uml-skill
/plugin install staruml-uml-skill@staruml-uml-skill
```

**Autre agent compatible avec les skills** : copie le dossier `skills/uml-diagram` dans le dossier de skills de ton agent (par exemple `.agents/skills/` dans ton projet).

### 2. Connecter StarUML

Choisis selon ta version de StarUML.

#### StarUML 8.1 ou plus (recommandé)

Il faut [Node.js](https://nodejs.org) 22 ou plus.

**Claude Code** :

```bash
claude mcp add staruml-mcp-server -- npx -y staruml-mcp-server@0.3
```

**Autre client MCP** : ajoute le contenu de [`config/staruml-8.example.json`](config/staruml-8.example.json) à ta configuration.

Ouvre un projet dans StarUML. Au premier appel de l'agent, clique sur **Allow**.

#### StarUML 6 ou 7

<details>
<summary>Étapes pour StarUML 6 ou 7</summary>

Cette voie utilise les serveurs communautaires de [pontasan](https://github.com/pontasan). L'extension `staruml-controller` n'est plus maintenue par son auteur : préfère StarUML 8 si tu peux.

Il faut Node.js 20 ou plus, et Git.

> **Sécurité.** Le Controller accepte les connexions venant du réseau, en HTTP non chiffré. Utilise la version 2.0.0 ou plus : les versions 1.x n'ont pas de mot de passe. Évite de le lancer sur un Wi-Fi public et arrête-le après usage (`Tools > StarUML Controller > Stop Server`).

1. Ferme StarUML, puis place l'extension **StarUML Controller 2.0.0** dans son dossier d'extensions.

   Windows (PowerShell) :

   ```powershell
   git clone --branch 2.0.0 https://github.com/pontasan/staruml-controller.git "$env:APPDATA\StarUML\extensions\user\staruml-controller"
   ```

   macOS :

   ```bash
   git clone --branch 2.0.0 https://github.com/pontasan/staruml-controller.git "$HOME/Library/Application Support/StarUML/extensions/user/staruml-controller"
   ```

2. Crée un dossier `staruml-mcp`, place-toi dedans et télécharge les serveurs. Garde-les côte à côte :

   ```bash
   git clone --branch 2.0.0 https://github.com/pontasan/staruml-controller-mcp-core.git
   git clone --branch 2.0.0 https://github.com/pontasan/staruml-controller-class-mcp.git
   git clone --branch 2.0.0 https://github.com/pontasan/staruml-controller-usecase-mcp.git
   git clone --branch 2.0.0 https://github.com/pontasan/staruml-controller-seq-mcp.git
   ```

3. Compile-les, **`core` en premier** :

   ```bash
   npm install --prefix staruml-controller-mcp-core
   npm run build --prefix staruml-controller-mcp-core
   npm install --prefix staruml-controller-class-mcp
   npm run build --prefix staruml-controller-class-mcp
   npm install --prefix staruml-controller-usecase-mcp
   npm run build --prefix staruml-controller-usecase-mcp
   npm install --prefix staruml-controller-seq-mcp
   npm run build --prefix staruml-controller-seq-mcp
   ```

4. Dans StarUML : `Tools > StarUML Controller > Start Server`. Garde le port `12345` et copie le mot de passe affiché.
5. Ajoute [`config/staruml-7.example.json`](config/staruml-7.example.json) à la configuration de ton client MCP. Remplace `/CHEMIN/VERS` et `VOTRE_MOT_DE_PASSE`. Ne publie jamais ce mot de passe.

   Avec StarUML 6, retire l'entrée `staruml-mcp-server` : le serveur officiel demande StarUML 7 ou plus.

</details>

### 3. Vérifier

Redémarre ton agent, ouvre un projet vide dans StarUML, puis demande :

> Fais le diagramme de classes d'une bibliothèque dans StarUML : Ouvrage, Exemplaire, Prêt et Lecteur.

## En cas de problème

| Problème | Solution |
|---|---|
| L'agent ne se connecte pas (StarUML 8) | `Preferences > API Server > Run on Start`, puis redémarre StarUML |
| L'agent ne se connecte pas (StarUML 6 ou 7) | Relance `Tools > StarUML Controller > Start Server` |
| Erreur 401 (StarUML 6 ou 7) | Le mot de passe de la configuration doit être celui de StarUML |
| Trop d'outils pour ton agent (StarUML 6 ou 7) | N'active que le serveur du diagramme en cours |

## Contribuer

Les issues et les pull requests sont bienvenues. Pour un problème de rendu, indique ta version de StarUML, ton agent et la demande exacte.

## Crédits

- [staruml-mcp-server](https://github.com/staruml/staruml-mcp-server), le serveur MCP officiel de StarUML
- [Serveurs StarUML Controller](https://github.com/pontasan/staruml-controller-mcp), par pontasan

Ces projets sont indépendants de ce dépôt, qui n'est pas affilié à StarUML.

## Licence

[MIT](LICENSE)
