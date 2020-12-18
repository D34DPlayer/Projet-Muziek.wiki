# Cahier des charges
## Présentation du projet
L’objectif du projet est d’offrir une interface (en ligne de commande en un premier temps et puis une interface graphique), permettant à l’utilisateur de gérer ses titres préférés, de les organiser en playlists et pouvoir exporter et importer ces playlists pour les partager avec d'autres utilisateurs.
Accessoirement un système pour télécharger ces titres et les écouter depuis l’application et un système pour exporter les playlists vers les plateformes de streaming populaires pourraient être intégrés en fonction de la difficulté de ceux-ci.
## Cible
La cible du projet sont les jeunes de 16-25 ans qui utilisent YouTube quotidiennement pour écouter de la musique. Ils se débrouillent bien avec la technologie en général. La cible pourra plus facilement créer des playlists et les gérer plus facilement.
Contraintes et charte graphique
Le projet devra être effectué en Python, avec deux interfaces utilisateur: en ligne de commande et graphique. On ne fera pas de développement web.
Aucune charte graphique ne doit être suivie.
## Délais de réalisation
MVP à rendre pour après la semaine de Toussaint. Des mises à jour régulières seront disponibles toutes les deux semaines.
## Spécifications fonctionnelles (User Stories)
En tant qu’utilisateur, j’aimerais pouvoir enregistrer mes titres préférés dans l’application, pour pouvoir voir l’ensemble.

En tant qu’utilisateur, j’aimerais pouvoir regrouper des titres en de playlists, pour pouvoir regrouper ces titres en des ensembles cohérents.

En tant qu’utilisateur, j’aimerais pouvoir partager mes playlists avec les autres utilisateurs de l’application et pouvoir en recevoir.

En tant qu’utilisateur, j’aimerais pouvoir télécharger les titres en question avec l’aide des liens YT, pour pouvoir y accéder sans devoir être en ligne.

~~En tant qu’utilisateur, j’aimerais pouvoir écouter les titres d’une certaine playlist directement sur l’application, pour ne pas devoir bouger vers un service tiers.~~ *Compliqué sans que l'utilisateur installe un autre reproducteur que l'on puisse controller à distance. HTML5 est une possiblité mais il faudrait avoir un serveur web.*

En tant qu’utilisateur, j’aimerais que les titres téléchargés contiennent les bonnes métadonnées. 

En tant qu’utilisateur, j’aimerais pouvoir exporter mes playlists vers des services de streaming externes, tels que YT lui-même, pour me faciliter l’écoute sur des dispositifs non compatibles avec l’application.

En tant qu’utilisateur, j’aimerais pouvoir filtrer mes titres en fonction des artistes, des albums ou du genre de ceux-ci pour pouvoir les retrouver plus facilement.

En tant qu’utilisateur, j’aimerais pouvoir ajouter des notes/commentaires aux titres pour me souvenir pourquoi j’ai rajouté cette musique.
## Spécifications techniques
Une base de données SQLite 3 sera l’endroit principal où l’on stockera les données.

Pour pouvoir exporter des playlists sur YouTube, l’utilisateur devra accepter une autorisation [OAuth2 sur YouTube](https://developers.google.com/youtube/v3/guides/authentication).

Pour exporter une playliste, un code JSON est généré et sauvegardé dans un fichier choisi par l’utilisateur.

Le partage d’une playlist se fera sous la forme de code JSON, compressé et encodé en base64.

L’outil youtube-dl sera utilisé pour télécharger les chansons depuis YouTube.

~~L’écoute des chansons téléchargées se fera via [MPD](https://www.musicpd.org/).~~ *MPD est compliqué à mettre en place pour un utilisateur lambda.*

Un système d’autocomplétion des métadonnées (informations sur un titre) pourrait être créé en utilisant des outils tels que [MusicBrainz](https://musicbrainz.org/), [Discogs](https://www.discogs.com/), and [Beatport](https://www.beatport.com/).