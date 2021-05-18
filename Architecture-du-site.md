# Architecture finale du projet :

``` shell
├── backend
|   ├── node_modules
|   ├── index.js
|   └── package.json
|
├── frontend
|   ├── node_modules
|   ├── package.json
|   ├── public
|   └── src
|       ├── .js App.js
|       ├── css
|       |   └── .css
|       ├── components
|       |   └── .js
|       └── img
|           └── .jpg .png .jpeg
|
├──  .vscode
└── .gitignore
```

***
# Explication du choix de l'architecture

Nous avons choisi cette architecture car elle permet tout d'abord de séparer facilement le code coté frontend de celui du backend. Mais c'est également celle proposée lors de l'installation de React et de Node.js (création de l'architecture "de base" avec les commandes appropriées).
Nous avons ensuite personnalisé certains dossier afin d'avoir un travail de groupe plus propre ;

## Architecture backend : 

* node_module : contient tous les modules installés dans Node.js, se modifie automatiquement.
* index.js : fichier contenant tous les traitements de requêtes (API) provenant du frontend ainsi que la connexion à notre base de données
* package.json : contient toutes les dépendances installées dans cette branche backend permettant ainsi d'installer tout ce qui est nécessaire pour le déploiement de notre site (npm install)

## Architecture frontend : 

* node_module : même utilité pour le frontend
* package.json : même utilité pour le frontend
* public : contient les fichiers de base lors de la création d'un application React pour la 1e fois.
* scr : dossier contenant toutes nos ressources du front end dont
* .js/App.js : Chacune de nos pages javascript complètes ainsi que notre fichier js qui comprend toutes nos routes (= App.js) 
* css : dossier contenant tous nos stylesheets
* .css : tous les stylesheets différents (1 css / page)
* components : dossier comportant tous nos composants React (nomComponent.js)
* .js : ensemble de nos composants utilisés au travers de notre application
* img : comporte toutes nos images qui sont présentes dans le site web
* .jpg .png .jpeg : différents formats d'image que l'on peut retrouver


## Autres

* .gitignore : fichier qui reprends l'ensemble des fichiers à ne pas inclure lors d'un commit sur Github
* .vscode : paramètres propre au VisualStudio de chacun



