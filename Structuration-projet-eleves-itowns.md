Le but est d'organiser un projet basé sur **itowns**, comme un dépôt git, dont une branche contient le code source d'itowns, et la branche master contient le code source du projet.

On va supposer qu'on a déjà crée un dépôt sur github appelé `monProjetItowns`, qui est donc vide à ce stade, son url est du type https://github.com/johndoe/monProjetItowns.git

Une manière de faire est la suivante : 
* On clone itowns dans le répertoire du futur projet
```sh
~/code/js$ git clone https://github.com/iTowns/itowns.git monProjet
```
* On renomme la branche *master* en *itowns*
```sh
~/code/js$ cd monProjet/
~/code/js/monProjet$ git branch -m itowns
```
* On crée une branche vide *master*
```sh
~/code/js/monProjet$ git checkout --orphan master
Basculement sur la nouvelle branche 'master'
~/code/js/monProjet$ git rm -rf .
```

On va ensuite changer l'url de *origin* (qui pointait sur https://github.com/iTowns/itowns.git, puisqu'on est parti de là avec le `git clone` du départ) vers notre dépôt GitHub : 
```sh
~/code/js/monProjet$ git remote set-url origin https://github.com/johndoe/monProjetItowns.git
```
Enfin, on pourra classiquement pusher nos modifications vers notre dépôt : 
```sh
~/code/js/monProjet$ git push origin master
```
ou, pour les modifications apportées à notre branche correspondant au code d'itowns
```sh
~/code/js/monProjet$ git push origin itowns
```

Pour avoir une démo "live" du site, il suffira ensuite de changer dans les paramètres du projet : 

Settings > Github pages > Source > master branch (puis "Save")

pour que le site soit accessible à l'adresse https://johndoe.github.io/monProjetItowns

Si le projet est du type webpack, on n'oubliera pas de commiter le bundle (en général le dossier dist/), et à ne pas le mettre dans le fichier `.gitignore`...