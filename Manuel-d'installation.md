# Manuel d'installation

Vous retrouverez ci-dessous les différentes étapes d'installation afin de posséder les bibliothèques nécessaires au bon déployement de notre application.

## Backend - Frontend
Afin de déployer notre application au niveau du code, il est nécessaire d'installer plusieurs éléments. Vous trouverez une première partie détaillant les différentes dépendances à avoir, et une seconde partie détaillant chaque commande nécessaire à la réalisation de l'étape. <br> 


1. Il est nécessaire de posséder ```Node.js```. (a)

2. Il est également nécessaire de possèder ```npm```. (b)

3. Il est ensuite nécessaire de posséder ```PM2```, qui va nous permettre de lancer Node.js en arrière plan par la suite.

4. Il est ensuite nécessaire d'installer un serveur web. Dans notre cas, nous utiliserons ```Nginx```.

5. Lorsque Nginx sera configuré convenablement, il sera alors nécessaire de ```redémarrer NGINX```.

6. Une fois que toute la partie installation technique est faite, il faut ensuite installer l'application. ```Rôle de cette commande ```

7. Nous ```clonons``` ensuite le github adéquat, qui possède le code. (e)

8. Il faut vérifier que le ```backend``` possède toutes ses dépendances.

9. Il est également nécessaire d'appliquer la même vérifications du côté ```frontend```.

10. Nous devons ensuite, depuis le dossier frontend, ```build``` le code, afin de le rendre utilisable pour le backend.

11. Il est dès lors possible de ```lancer l'application``` via le fichier index.js côté backend.

***

<details>
<summary>DETAILS DES COMMANDES</summary><br>

```shell
(1) sudo apt install nodejs
```

```shell
(2) sudo apt install npm
```

```shell
(3) sudo npm i pm2 -g
```

```shell
(4) sudo apt install nginx
```

```shell
(5) sudo service nginx restart
```

```shell
(6) curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
```

```shell
(7) git clone https://github.com/Youichii/Dev-Web-III---Projet.git
```

```shell
(8) npm install
```

```shell
(9) npm install
```

```shell
(10) npm run build
```

```shell
(11) pm2 start index.js
```
</details>

## DB
Afin de déployer notre application au niveau de la base de données, il est nécessaire d'installer plusieurs éléments. Vous trouverez une première partie détaillant les différentes dépendances à avoir, et une seconde partie détaillant chaque commande nécessaire à la réalisation de l'étape.

12. Il faut commencer par installer ```docker```. (c)

13. Après cela, il faut installer ```docker-compose```. (d)

14. Ensuite, il faut configurer les différents fichiers. Pour plus de détails, je vous renvoie à cette page-ci.

***

<details>
<summary>DETAILS DES COMMANDES</summary><br>

```shell 
(12) sudo apt-get remove docker docker-engine docker.io containerd runc

(12) sudo apt-get install apt-transport-https ca-certificates curl gnupg lsb-release

(12) curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

(12) echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/debian \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

(12) sudo apt-get install docker-ce docker-ce-cli containerd.io
```

```shell
(13) sudo curl -L "https://github.com/docker/compose/releases/download/1.29.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

(13) sudo chmod +x /usr/local/bin/docker-compose
```
</details>


# Sources
(a) (https://linuxconfig.org/how-to-install-node-js-on-linux)
(b) (https://www.geeksforgeeks.org/installation-of-node-js-on-linux/)
(c) https://docs.docker.com/engine/install/debian/
(d) https://docs.docker.com/compose/install/
(e) (https://www.technipages.com/how-to-clone-a-git-repository-in-linux)


<h6>Les différentes sources utilisées peuvent être retrouvées à cette [[page-ci|https://github.com/Youichii/Dev-Web-III---Projet/wiki/Sources#manuel-dinstallation]].</h6>