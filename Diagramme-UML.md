![Diagramme UML](https://github.com/D34DPlayer/Projet-Muziek/blob/master/images/Diagramme_UML.png)

## Explication des liens :
### Groupe :
`Composition -> Titre` : Mets en lien les artistes avec les chanson qu'ils ont produit, un titre ne peut exister sans son groupe.

`Composition -> Album` : Mets en lien les artistes avec les albums qu'ils ont produit, un album ne peut exister sans son groupe.

### Album :
`Aggregation -> Titre` : Mets en lien les albums avec les titres qui y sont référencés, ces titres peuvent toujours exister sans un album et vice-versa. 
### Titre :
`Aggregation -> Groupe` : Mets en lien les titres avec les groupes qui sont apparus en featuring dans ceux-ci, ces groupes peut toujours exister sans une chanson en featuring et vice-versa.

`Composition -> Commentaire` : Mets en lien les titres avec les commentaires dessus, un commentaire ne peut exister sans son titre.
### Playlist :
`Aggregation -> Titre` : Mets en lien les playlists avec les titres qui y sont référencés, ces titres peuvent toujours exister sans une playlist et vice-versa.
### Utilisateur :
`Aggregation -> Titre` : Mets en lien les utilisateurs avec les titres dans leur bibliothèque personnelle, ces titres peut toujours exister sans ce lien et vice-versa.

`Composition -> Commentaire` : Mets en lien les utilisateurs avec les commentaires qu'ils ont écrit, un commentaire ne peut exister sans son utilisateur.

`Composition -> Playlist` : Mets en lien les utilisateurs avec les playlist qu'ils ont créé, une playlist ne peut exister sans son utilisateur.