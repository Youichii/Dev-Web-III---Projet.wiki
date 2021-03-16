# Arborescence des fichiers selon Node.js et React

```shell
├── bin  #répertoire qui enregistre le processus de démarrage pour le serveur 
|   └── www.js  # fichier centre du projet express app qui crée un serveur HTTP et passe app comme gestionnaire ; on peut y configurer le port d'écoute pour les requêtes HTTP (port 3000 = port par défaut) ; ce fichier est la configuration pour créer et exécuter le serveur Node.js
|
├── .vscode  #dossier créer par VScode pour ajouter le gitignore
|
├── build  #dossier de l'application complet prête à être déployée (ne nécessite plus aucune modification du développeur) avec la commande npm run build
|   └── static
|
├── node_modules  #répertoire contenant tous les modules Express, pas besoin de modifier les fichiers dans ce répertoire
|
├── public  #contient les ressources statiques qui ne sont traitées par aucun compilateur (icônes, images, html,...) 
|   ├── images
|   ├── icônes
|   └── .html
| 
├── routes  #contient les processus de routage, processus gérant quel traitement doit être exécuté ou renvoyé en réponse à une demande du client
|   ├── index.js
|   └── users.js
|
├── src  # dossier qui contient tous les scripts, feuilles de style et composants React
|   ├── app.js  #démarre le serveur web, toute la logique de configuration doit se trouver dans ce fichier
|   ├── index.js  #fichier .js qui permet d'effectuer le rendu de chaque .html grâce à react
|   ├── database.js  #toutes les commandes relatives à la modification de la BD
|   ├── .css
|   └── components # tous les fichiers .js en react et qui reprennent des élément dynamiques en html
|       └── react.js
|
├── package.json  #fichier qui définit le nom du projet et ses informations de version
└── package-lock.json
```

[[Sources|https://github.com/Youichii/Dev-Web-III---Projet/wiki/Sources#choix-hi%C3%A9rarchie-des-fichiers-selon-nodejs]]
[[Sources|https://www.youtube.com/watch?v=w7ejDZ8SWv8&t=2737s&ab_channel=TraversyMedia]]