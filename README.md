# Challenge de la saison : O'Recipes

## Présentation

Salut intrépide développeur 👋. Il paraît que tu es en pleine découverte de Svelte ? C'est une bonne idée ! C'est un framework front-end pas mal pour débuter !

On te propose de travailler sur un projet fil rouge tout au long de cette saison : réaliser une application Web de gestion de recettes de cuisine 🍽️.

Ce repository est celui dans lequel tu écriras le code pour les différents challenges. Un énoncé est fourni chaque jour.

Dans ce repository les fichiers nécessaires sont en place, des images de recettes sont disponibles dans le dossier _public_.

Les fichiers que tu peux avoir besoin de modifier pour les challenges sont : _index.html_, _src/app.css_, _src/App.svelte_. Les autres fichiers c'est pour les outils (notamment Svelte et npm) et la configuration de ces outils. 

## Démarrage du premier challenge

Ouvre un terminal (tu peux utiliser celui qui est intégré dans VSCode), vérifie que tu es bien dans le dossier de ton challenge, pour cela tu peux utiliser par exemple la commande `ls` pour lister les fichiers et dossiers du répertoire de travail du terminal : tu devrais voir notamment un fichier _package.json_.

Ce fichier, associé au fichier _package-lock.json_, permet de lister précisément les dépendances du projet, les _packages npm_ dont le projet a besoin pour fonctionner. 

Quand on ouvre un projet configuré pour utiliser _npm_ et qu'il y a pas encore de dossier node_modules, il faut lancer la commande `npm install` (ou `npm i` en raccourci) pour télécharger les dépendances du projet.

Ensuite, pour voir le résultat de ton travail dans un navigateur pendant que tu codes, il faut que tu lances la commande `npm run dev` => le résultat est disponible généralement sur l'URL http://localhost:5173, la commande indique l'URL de déploiement (ça peut être le port 5174, 5175 etc si tu as déjà d'autres projets lancés).

Cette commande `npm run dev` surveille les modifications faites sur le code (au moment où un fichier est enregistré) et transforme les fichiers en code JavaScript optimisé et compréhensible par un navigateur, il ne faut donc pas l'arrêter. Si tu l'arrêtes par erreur, tu peux la relancer. Il faudra que tu lances cette commande chaque jour pour ton challenge. Le terminal dans lequel la commande est lancée n'est pas disponible pour appliquer d'autres commandes, donc pour commit il faudra que tu ouvres un autre terminal 😉.

## Conseil

Il est conseillé de bien suivre la correction de chaque challenge et de récupérer le code du formateur si ton code n'était pas au point, comme ça tu partiras sur une bonne base pour le challenge suivant 💪

**À partir du second challenge**, pour récupérer facilement le code du formateur, tu peux lancer la commande `./update-teacher.sh`.

Il faut être dans le dépôt courant pour lancer la commande et indiquer le lien git SSH du dépôt du formateur (`git@github.com/.../XYZ.git`).

Cette commande permet de :

- copier le code du formateur dans ton dépôt
- faire automatiquement un `commit` sur la version du code de ton formateur
- mettre en place les dépendances npm.

