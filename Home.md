# Procédure de développement

## Règles du git
1. On ne commit/push rien sur la branche master.
2. Tout est fait sur la branch dev.
3. Une fois une version abouti (fonctionnalités prévus OK), une pull request vers master est créée.

## Convention de codage
* On essaye de coller à celle du prof (nom de variable = nom de classe, etc)

# Fonctionnement de GIT

**Changer de branche**
`git checkout <nom>`

**Créer une branche**
`git branch <nom>`

**Ajouter des fichiers**
`git add <fichier1> <fichier2>`
`git add . // Ajoute tous les fichiers/dossier modifiés`

**Commiter**
`git commit -m "mon message"`

**Pusher**
`git push -u origin <branche>`