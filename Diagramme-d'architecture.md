![Diagramme d'architecture](https://github.com/D34DPlayer/Projet-Muziek/blob/master/Diagramme%20d'_architecture.png)

- L'application utilise une base de données SQLite3 pour stocker les informations nécessaires, dans le code, l'interaction entre les deux se fait via la libraire `database`.

- L'application a deux interfaces pour interagir avec l'utilisateur, une en ligne de commande et une graphique, dans le code, la gestion des deux se fait via les libraires `cli` et `gui` respectivement.

- L'application se connecte aux serveurs YouTube pour télécharger les titres et pour se connecter dans un compte pour pouvoir y créer des playlists, dans le code, le téléchargement se fait via la librairie `downloader` et l'authentification via la librairie `auth.youtube`.


## Diagramme DB
![Diagramme DB](https://cdn.discordapp.com/attachments/758587343128494101/780359850609606666/unknown.png)