Les messages de commit doivent être clairs, concis et refléter précisément les modifications apportées. Voici les conventions à suivre :

### Types de Commits:
**[Fix]** : Correction de bugs.
<br>
**[Add]** : Ajout de nouvelles fonctionnalités.
<br>
**[Update]** : Mise à jour de fonctionnalités existantes.
<br>
**[Refactor]** : Réorganisation ou amélioration du code sans changement de fonctionnalité.
<br>
**[Docs]** : Modifications ou ajouts à la documentation.
<br>
**[Style]** : Changements de style (formatage, espaces, etc.) sans impact sur le code fonctionnel.
<br>
**[Test]** : Ajout ou modification de tests.

#### Contenu des Commits
Chaque commit doit être détaillé pour assurer une compréhension claire des modifications et faciliter le suivi des changements. Voici les éléments à inclure :

#### Une description du Commit
Le message de commit doit commencer par une ligne courte et concise, suivie, si nécessaire, d'une description plus détaillée séparée par une ligne vide.

#### Une référence aux Issues
Référencer les issues pertinentes pour relier les commits aux problèmes ou fonctionnalités en cours de développement.

Ex:
git commit -m "[Fix] La queue du centipede se déplace maintenant normalement"