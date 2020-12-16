Tout d'abord, nous discutons à l'avance sur quoi on va travailler pour éviter les conflits et éviter de faire deux fois la même chose.
Nous travaillons généralement sur des fonctionnalités bien distinctes pour éviter un maximum les conflits, ce qui nous permet de nous focaliser sur l'implémentation plutôt que sur les conflits.

Lorsque nous nous attaquons à l'implémentation d'une fonctionnalité plus importante, nous travaillons sur une branche séparée pour pouvoir avoir plus de liberté sans impacter le code de l'autre.

## Analyse du travail effectué

Un des "problèmes" les plus importants avec comment on a géré ce projet-ci est que cela n'a marché que parce que on était que deux, dans un projet d'une plus grande envergure ou avec plus de contributeurs des changements devraient être mis en place:

- Utiliser un outil tel que Trello pour que tous les contributeurs aient un aperçu direct de l'avancement du projet et puissent s'assigner des tâches/fonctionnalités à faire.
- Avoir une meilleure gestion des branches git:
  - garder la branche master que pour des releases et y mettre les workflows de déploiement.
  - avoir une branche dev qui n'acceptera que des pull requests de sous-branches.
  - avoir des branches filles de la branche dev pour chacune des fonctionnalités à implementer.
- Se servir encore plus des User Stories définies dans le CdC, et les inclure dans le Trello et y faire référence lors des pull requests.
- Mettre en place des codes de conduite et des règles pour les contribution, notamment un format pour les commits et pull requests.
- Se servir des Issues github référencer les User Stories.