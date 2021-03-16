# Arborescence des fichiers selon Node.js et React

```shell
├── bin  #répertoire qui enregistre le processus de démarrage pour le serveur 
|   └── www.js  # fichier centre du projet express app qui crée un serveur HTTP et passe app comme gestionnaire ; on peut y configurer le port d'écoute pour les requêtes HTTP (port 3000 = port par défaut) ; ce fichier est la configuration pour créer et exécuter le serveur Node.js
|
├── node_modules  #répertoire contenant tous les modules Express, pas besoin de modifier les fichiers dans ce répertoire
|
├── public  #contient les ressources statiques qui ne sont traitées par aucun compilateur (JavaScript, CSS, img, .etc) 
|   ├── images
|   ├── javascripts
|   └── style sheets
|
├── routes  #contient les processus de routage, processus gérant quel traitement doit être exécuté ou renvoyé en réponse à une demande du client
|   ├── index.js
|   └── users.js
|
├── views  #contient toutes les views, autrement dit les fichiers HTML/ejs
|
├── app.js  #démarre le serveur web, toute la logique de configuration doit se trouver dans ce fichier
|
├── package.json  #fichier qui définit le nom du projet et ses informations de version
```

[[Sources|https://github.com/Youichii/Dev-Web-III---Projet/wiki/Sources#choix-hi%C3%A9rarchie-des-fichiers-selon-nodejs]]