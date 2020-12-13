![Diagramme d'architecture](https://github.com/D34DPlayer/Projet-Muziek/blob/master/images/Diagramme_architecture.png)

- L'application utilise une base de données SQLite3 pour stocker les informations nécessaires, dans le code, l'interaction entre les deux se fait via la libraire `database`.

- L'application a deux interfaces pour interagir avec l'utilisateur, une en ligne de commande et une graphique, dans le code, la gestion des deux se fait via les libraires `cli` et `gui` respectivement.

- L'application se connecte aux serveurs YouTube pour télécharger les titres et pour se connecter dans un compte pour pouvoir y créer des playlists, dans le code, le téléchargement se fait via la librairie `downloader` et l'authentification via la librairie `youtube_api`.

### OAuth2.0
Pour que l'application puisse récupérer/modifier les playlists de l'utilisateur sur YouTube, l'application doit utiliser l'OAuth2.0 de Google.
Le mécanisme de l'OAuth est le suivant:
1. Premièrement, l'application doit rediriger l'utilisateur vers les serveurs de Google, où ils pourront se connecter et accepter l'authentification.
2. Ensuite, les serveurs de Google redirigent l'utilisateur vers un site web avec le résultat de l'authentification. Ce site de callback est définit dans l'étape 1. Dans les données que les serveurs envoient, se trouve une clé d'accès à l'API YouTube.
3. L'application doit, à intervalle régulier, mettre à jour la clé d'accès. Sinon, l'application devra recommencer à l'étape 1.

## Diagramme DB
![Diagramme DB](https://cdn.discordapp.com/attachments/661016949509193740/782893289736765480/unknown.png)