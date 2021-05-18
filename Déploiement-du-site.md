# Déploiement du site

Une fois que tous les éléments nécessaires sont installés (cfr [[Manuel d'installation|https://github.com/Youichii/Dev-Web-III---Projet/wiki/Manuel-d'installation#backend---frontend]]), il va être possible de déployer le code. <br>
Pour ce faire, il faut suivre les étapes suivantes : 

#### 1. Télécharger le code à déployer. (e)
```shell
git clone https://github.com/Youichii/Dev-Web-III---Projet.git
```

#### 2. Installer toutes les dépendances du backend, depuis le dossier backend.
```shell
npm install
```

#### 3. Installer toutes les dépendances du frontend, depuis le dossier frontend.
```shell
npm install
```

#### 4. Faire un build (explications) du frontend, et ce, depuis le dossier frontend.
```shell
npm run build
```

#### 5. Le fichier index.js côté backend possède les lignes suivantes.
```shell
var path = require('path');
app.use(express.static(path.join(__dirname, '../frontend/build'))); 
app.get('/', (req,res) => {
  res.sendFile(path.join(__dirname, '../frontend/build/index.html'));
});
```

#### 6. Lancer le code en arrière plan.
```shell
pm2 start index.js
```

#### 7. Redémarrer le serveur web ; Nginx. 
```shell
sudo service nginx restart
```

# Sources
* (e) (https://www.technipages.com/how-to-clone-a-git-repository-in-linux)
