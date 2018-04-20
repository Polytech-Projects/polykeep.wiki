# Framework / API utilisés
* [Java Spring](https://spring.io/)
* [Iconic (icons)](https://useiconic.com/)
* [AngularJS](https://angularjs.org/)

# Procédure de développement

**[Suivi du projet](https://github.com/Polytech-Projects/polykeep/projects/1)**

## Régles du git
1. On ne commit/push rien sur la branche master.
2. Tout est fait sur la branch dev.
3. Une fois une version abouti (fonctionnalités prévus OK), une pull request vers master est créée.

## Convention de codage
* On essaye de coller à celle du prof (nom de variable = nom de classe, etc)

***

# Fonctionnement de GIT

**Vérifier la branche actuelle**
`git branch`
![image-git-branch](https://image.noelshack.com/fichiers/2018/16/1/1523906176-ex.png)

**Créer une branche**
`git branch <branche>`

**Changer de branche**
`git checkout <branche>`

**Ajouter des fichiers**
`git add <fichier1> <fichier2>`
`git add . // Ajoute tous les fichiers/dossier modifiés`

**Commiter**
`git commit -m "mon message"`

**Pusher**
`git push -u origin <branche>`