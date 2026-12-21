<p align="center">
  <img src="assets/regroupe-immo-icon.png" width="96" height="96" alt="Regroupe Immo">
</p>

# Regroupe Immo : serveur MCP

Toutes les annonces immobilières de France dans votre assistant IA.

[![Regroupe Immo sur Glama](https://glama.ai/mcp/connectors/fr.regroupe-immo/regroupe-immo/badges/score.svg)](https://glama.ai/mcp/connectors/fr.regroupe-immo/regroupe-immo)

[Regroupe Immo](https://regroupe-immo.fr) réunit au même endroit les annonces de biens à vendre de toute la France :
grands portails, réseaux et sites d'agences, notaires, ventes aux enchères et particuliers. Plus de 7 millions
d'annonces venues de plus de 10 000 sites, avec l'historique des prix, l'adresse retrouvée, les ventes DVF voisines,
le marché de la commune et le quartier.

Le serveur MCP (Model Context Protocol) branche votre compte Regroupe Immo sur Claude, ChatGPT, Perplexity, Claude Code
ou tout autre assistant compatible. Demandez en langage naturel : l'assistant cherche dans toutes les annonces, compare les
biens, lit les ventes DVF et le marché d'une commune, et gère vos recherches enregistrées, vos alertes et vos favoris,
avec votre compte.

Ce dépôt contient la documentation du serveur. Le serveur est hébergé par Regroupe Immo ; son code n'est pas publié.

| | |
|---|---|
| Adresse du serveur | `https://mcp.regroupe-immo.fr` |
| Transport | Streamable HTTP |
| Connexion | OAuth 2.1 avec votre compte Regroupe Immo (enregistrement dynamique du client, PKCE S256) ; aucune clé d'API |
| Outils | 16 |
| Périmètre | biens à vendre en France, métropole et outre-mer |
| Langue | français |
| Registre MCP officiel | `fr.regroupe-immo/regroupe-immo` |
| Guide complet | https://dev.regroupe-immo.fr/mcp |

## Compte

Un compte Regroupe Immo suffit, gratuit ou payant. L'assistant voit les mêmes données que votre offre, comme dans la
web app :

- **Pro ou Équipe** (et pendant l'essai de Pro, 10 jours sans carte bancaire) : tout, en temps réel. Chaque annonce
  dès sa mise en ligne, l'estimation, les ventes DVF, le marché de la commune.
- **Gratuit** : les annonces seules, 24 h après leur mise en ligne.

Offres : https://regroupe-immo.fr/tarifs

## Brancher votre assistant

### Claude

Regroupe Immo est dans l'annuaire des connecteurs de Claude, le même sur claude.ai, l'application de bureau et le
téléphone :

1. Ouvrez la [fiche Regroupe Immo de l'annuaire](https://claude.ai/directory/connectors/regroupe-immo), ou cherchez
   « Regroupe Immo » dans la page Connecteurs de Claude.
2. Cliquez sur « Connecter » : une page Regroupe Immo s'ouvre. Connectez-vous si besoin, puis autorisez l'accès.
3. Dans une conversation, activez Regroupe Immo dans le menu des outils.

Offres Team et Enterprise de Claude : un propriétaire de l'organisation ajoute d'abord le connecteur, puis chacun se
connecte avec son propre compte Regroupe Immo. Sans accès à l'annuaire, « Ajouter un connecteur personnalisé » avec
l'adresse du serveur fonctionne aussi.

### ChatGPT

Regroupe Immo est dans l'annuaire des plugins de ChatGPT, le même sur chatgpt.com, l'application de bureau, le
téléphone et Codex :

1. Ouvrez la [fiche Regroupe Immo de l'annuaire](https://chatgpt.com/plugins/plugin_asdk_app_6b095efa35388191af56b6801c5532b8),
   ou cherchez « Regroupe Immo » dans la page Plugins de ChatGPT (barre latérale).
2. Installez le plugin, puis choisissez « Connecter » : une page Regroupe Immo s'ouvre. Connectez-vous si besoin, puis
   autorisez l'accès.
3. Dans une conversation, tapez `@` et choisissez Regroupe Immo (ou ouvrez le bouton « + » et cherchez son nom).

Dans Codex, une fois le plugin installé, ouvrez Sources dans une tâche, choisissez d'utiliser des plugins, puis Regroupe
Immo. L'accès aux plugins dépend de votre offre ChatGPT, de votre espace de travail et de votre pays ; dans un espace
Business ou Enterprise, un administrateur peut devoir l'autoriser. Sans accès à l'annuaire, « Ajouter un serveur MCP
personnalisé » (bouton « + » de la page Plugins) avec l'adresse `https://mcp.regroupe-immo.fr` et l'authentification
OAuth fonctionne aussi. Les libellés des menus peuvent varier selon la version de l'application.

### Perplexity

Tous les comptes, gratuit compris :

1. Ouvrez Plugins dans la barre latérale (`perplexity.ai/computer/plugins`).
2. Choisissez « Ajouter un élément personnalisé », puis « Importer un plugin depuis GitHub », et collez l'adresse de ce
   dépôt : `https://github.com/RegroupeImmo/regroupe-immo-mcp`.
3. Connectez-vous à Regroupe Immo et autorisez l'accès.
4. Dans Computer, tapez `/` et choisissez Regroupe Immo.

Le plugin tient en deux fichiers à la racine de ce dépôt : `plugin.json` (nom et description) et `mcp.json` (adresse
du serveur). Avec une offre Pro, Max ou Enterprise, vous pouvez aussi choisir « Ajouter un connecteur MCP », Remote,
adresse `https://mcp.regroupe-immo.fr`, authentification OAuth.

### Claude Code

```bash
claude mcp add --transport http regroupe-immo https://mcp.regroupe-immo.fr
```

Puis tapez `/mcp` dans Claude Code et choisissez `regroupe-immo` : le navigateur s'ouvre sur Regroupe Immo, vous
autorisez l'accès, et Claude Code reprend la main.

### opencode

Dans `opencode.json` (à la racine du projet, ou `~/.config/opencode/opencode.json` pour tous vos projets) :

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "regroupe-immo": { "type": "remote", "url": "https://mcp.regroupe-immo.fr" }
  }
}
```

Puis `opencode mcp auth regroupe-immo` : le navigateur s'ouvre sur Regroupe Immo, vous autorisez l'accès. Gardez
opencode ouvert jusqu'à la fin. `opencode mcp list` doit ensuite indiquer `regroupe-immo connected`.

### Cursor, VS Code, Le Chat et les autres

Tout client compatible MCP distant avec OAuth se branche avec la même adresse : déclarez un serveur distant en HTTP,
`https://mcp.regroupe-immo.fr`, et laissez le client lancer la connexion. Formes habituelles (voir la documentation
de votre client) :

```jsonc
// VS Code (.vscode/mcp.json)
{ "servers": { "regroupe-immo": { "type": "http", "url": "https://mcp.regroupe-immo.fr" } } }

// Cursor (mcp.json)
{ "mcpServers": { "regroupe-immo": { "url": "https://mcp.regroupe-immo.fr" } } }
```

## Les outils

L'assistant choisit lui-même les outils selon votre demande.

| Outil | Ce qu'il fait | Nature |
|---|---|---|
| `chercher_lieu` | Trouver le code INSEE d'une ville, d'un département ou d'une région | lecture |
| `rechercher_annonces` | Annonces d'un secteur, d'un rayon autour d'un lieu ou d'une recherche enregistrée, avec les filtres de la web app (type, prix, surface, terrain, pièces, chambres, DPE, étage, badge d'audit, viager, neuf…) et le tri | lecture |
| `voir_annonce` | Fiche complète d'un bien : description, liens des sites qui le publient, adresse retrouvée, historique de prix, risques, quartier | lecture |
| `audit_prix` | Estimation du moteur, fourchette, confiance, badge et ventes DVF comparables | lecture |
| `historique_annonce` | Modifications de prix et de liens d'un bien | lecture |
| `marche_commune` | Marché d'une commune : prix au m² des ventes DVF, indice de prix, annonces en vente | lecture |
| `ventes_dvf` | Ventes DVF d'une commune ou autour d'un point | lecture |
| `mes_recherches` | Vos recherches enregistrées et leurs alertes | lecture |
| `enregistrer_recherche` | Enregistrer une recherche, avec ou sans alerte | écriture |
| `modifier_recherche` | Modifier une recherche enregistrée : critères, nom, alertes | écriture (remplace) |
| `supprimer_recherche` | Supprimer une recherche enregistrée et ses alertes | suppression |
| `mes_favoris` | Vos annonces favorites | lecture |
| `ajouter_favori` | Ajouter une annonce à vos favoris | écriture |
| `retirer_favori` | Retirer une annonce de vos favoris | suppression |
| `mes_notifications` | Alertes reçues : nouvelles annonces, baisses de prix | lecture |
| `mon_compte` | Votre offre, vos limites et votre consommation du jour | lecture |

Chaque outil déclare `readOnlyHint` et `destructiveHint`. Chaque bien renvoyé porte son lien Regroupe Immo, qui ouvre
sa fiche dans la web app.

## Exemples de demandes

- « Avec Regroupe Immo, trouve les maisons avec piscine à moins de 400 000 € et à 25 km maximum de Toulouse. »
- « Quelles ventes DVF autour de ce bien, et à quel prix au m² ? »
- « Comment a évolué le prix au m² des appartements à Montpellier ? »
- « Montre-moi l'historique de prix et le quartier de cette annonce. »
- « Crée une alerte pour les T3 à Toulon sous 250 000 €. »
- « Lesquels de mes favoris ont baissé de prix ? »

## Le prix ne vient jamais d'une IA

L'estimation vient du moteur statistique de Regroupe Immo, calculée sur les ventes réelles (DVF) ; l'assistant ne fait
que la lire. Sans vente comparable, il n'y a pas d'estimation. L'audit donne les ventes utilisées, leurs poids et la
version du moteur.

## Mêmes règles que votre compte

- Mêmes données que votre offre (voir [Compte](#compte)).
- Mêmes limites de consultation du jour (annonces différentes et fiches détaillées), comptées avec la web app.
- Un compte suspendu l'est aussi pour l'assistant.

## Sécurité et confidentialité

- L'assistant ne voit jamais votre mot de passe : la connexion se fait sur Regroupe Immo, l'assistant ne reçoit qu'un
  jeton.
- Les jetons valent une heure et sont renouvelés automatiquement.
- Au moment d'autoriser, Regroupe Immo affiche l'adresse où vous serez renvoyé (claude.ai, chatgpt.com, localhost pour
  un client en ligne de commande…) : continuez seulement si vous la reconnaissez.
- Vous pouvez déconnecter un assistant à tout moment depuis votre [page Compte](https://app.regroupe-immo.fr/compte),
  carte « Assistants IA » : ses jetons cessent aussitôt de fonctionner.
- Politique de confidentialité, section Assistants IA : https://regroupe-immo.fr/confidentialite#assistants-ia

## Dépannage

1. **L'assistant répond sans passer par Regroupe Immo.** Citez-le dans votre demande : « Avec Regroupe Immo, … ». Dans
   ChatGPT, mentionnez-le avec `@` : sans cela, il cherche souvent sur le web.
2. **Regroupe Immo n'apparaît pas dans la conversation.** Dans Claude, ouvrez le menu des outils (bouton « + ») sous la
   zone de saisie : Regroupe Immo doit y être activé. Dans ChatGPT, tapez `@` puis Regroupe Immo : s'il ne s'affiche pas,
   installez d'abord le plugin depuis la page Plugins.
3. **L'assistant dit qu'il n'a pas accès à votre compte.** Dans Claude : Paramètres, Connecteurs, Regroupe Immo,
   Déconnecter puis Connecter. Dans ChatGPT : Paramètres, Plugins, Regroupe Immo, puis reconnectez votre compte.
   Ailleurs, retirez le serveur puis ajoutez-le de nouveau.
4. **Une réponse « réservé à Pro » ou « limite du jour atteinte ».** L'assistant a les droits de votre compte : voir
   [Compte](#compte).

Toujours bloqué ? Écrivez à contact@regroupe-immo.fr en précisant l'assistant utilisé.

## Liens

- Site : https://regroupe-immo.fr
- Guide MCP : https://dev.regroupe-immo.fr/mcp
- Portail développeurs (API publique) : https://dev.regroupe-immo.fr
- Annuaire des connecteurs de Claude : https://claude.ai/directory/connectors/regroupe-immo
- Annuaire des plugins de ChatGPT et de Codex : https://chatgpt.com/plugins/plugin_asdk_app_6b095efa35388191af56b6801c5532b8
- Offres : https://regroupe-immo.fr/tarifs
- Contact : contact@regroupe-immo.fr
