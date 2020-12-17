L'interface graphique aura une organisation semblable à celle du CLI, mais on sautera de commande en commande par un menu sur le côté et en cliquant sur des boutons/liens.

*Mettre à côté qui s'en occupera pour diviser le travail.*

![Apparence GUI](https://github.com/D34DPlayer/Projet-Muziek/blob/master/images/GUI.png)

L'interface est composée par les Classes suivantes:

- Une fenêtre principale. **MATHIEU, DONE**
- Un menu sur le côté (avec les "liens" vers les 4 catégories). **MATHIEU, DONE**
- Un bouton [+] pour ajouter un nouveau élément en fonction de la catégorie où l'on se trouve. **MATHIEU, WIP**
- Un conteneur dynamique qui affichera une des classes suivantes en fonction des boutons/liens clickés:
  - Une liste générale des groupes. **MATHIEU, DONE**
  - Une liste générale des chansons. **MATHIEU, DONE**
    + Un header avec des options pour filtrer la liste des chansons.
  - Une liste générale des albums. **MATHIEU, DONE**
  - Une liste générale des playlists. **MATHIEU, DONE**
  - Un affichage détaillé d'un groupe (avec des listes de leurs chansons et albums et option pour modifier) **CARLOS, DONE (manque intégration listes)**
  - Un affichage détaillé d'une chanson (avec option pour ajouter à playlist, télécharger/voir endroit de téléchargement et modifier) **CARLOS, DONE**
  - Un affichage détaillé d'un album (avec liste des chansons qui s'y trouvent et option pour modifier) **CARLOS, DONE**
  - Un affichage détaillé d'une playlist (avec liste des chansons et option pour tout télécharger) **CARLOS, DONE**
- Pop-up ajouter groupe. **CARLOS, DONE**
- Pop-up ajouter chanson. **CARLOS, DONE**
- Pop-up ajouter album. **CARLOS, DONE**
- Pop-up ajouter playlist. **CARLOS, DONE**
- Pop-up générique pour afficher une erreur. **CARLOS, DONE**

*Pour les pop-ups, il y aura des listes avec les options possibles (avec option d'ajout), ils pourront s'enchaîner, et seront aussi utilisés pour la modification*