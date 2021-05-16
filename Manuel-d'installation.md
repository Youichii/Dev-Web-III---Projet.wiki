# Manuel d'installation

Vous retrouverez ci-dessous les différentes étapes d'installation afin de déployer notre application ;

## Node.js - React
Afin de déployer notre application au niveau du code : 


1. Il est nécessaire de posséder Node.js, qu'il est donc possible d'installer grâce à la commande suivante (a) :

2. Il est également nécessaire de possèder npm, qu'il est possible d'installer grâce à la commande suivante (b) :

3. Nous installons ensuite PM2, qui va nous permettre de lancer Node.js en arrière plan par après ;

4. Il est ensuite nécessaire d'installer un serveur web. Nous avons décidé d'utiliser Nginx. Les commandes qui suivent permettent de l'installer ainsi que de le configurer :


5. Il faut ensuite modifier le fichier ```/etc/nginx/sites-available/default.conf``` et y placer les bonnes informations ;
<details>
<summary>&emsp; Voir la configuration</summary>

```
server {
	server_name  chicknfish.l2-1.ephec-ti.be;
	error_log  /etc/nginx/error.log;
	access_log  /etc/nginx/access.log;
        location / {
                proxy_pass http://localhost:3001; #whatever port your app runs on
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection 'upgrade';
                proxy_set_header Host $host;
                proxy_cache_bypass $http_upgrade;
        }
    #location /api {
    #    include proxy_params;
    #    proxy_pass http://localhost:5000;
    #}

    #error_page  404              /404.html;
    # redirect server error pages to the static page /50x.html
}
```

</details>


6. Le fichier nginx.conf est également à modifier ;
<details>
<summary>&emsp; Voir la configuration</summary>

```
user  nginx;
worker_processes  auto;

error_log  /var/log/nginx/error.log notice;
pid        /var/run/nginx.pid;


events {
    worker_connections  1024;
}


http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;
    server_tokens off;

    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    keepalive_timeout  65;

    #gzip  on;

    include /etc/nginx/conf.d/*.conf;

    client_body_buffer_size 1K;
    client_header_buffer_size 1k;
    client_max_body_size 1k;
    large_client_header_buffers 2 1k;

    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-XSS-Protection "1; mode=block";
}
```

</details>

7. Il est alors nécessaire de redémarrer NGINX 

8a. Une fois que toute la partie installation technique est faite, il va être possible de déployer la partie code. Nous commençons par exécuter la commande suivante ;

8b. Nous clonons ensuite le github adéquat, qui possède le code (e) : 

9. Ensuite, il est nécessaire que le fichier ```index.js``` présent dans le backend possède les lignes suivantes : 

<details>
<summary>Voir plus</summary>

```shell
var path = require('path'); 
app.use(express.static(path.join(__dirname, '../frontend/build'))); (index.js)
app.get('/', (req,res) => {
  res.sendFile(path.join(__dirname, '../frontend/build/index.html'));
});
```
</details>


10. Pour être sûr que le backend possède toutes ses dépendances, nous tapons la commande suivante depuis le dossier backend : 

11. Ensuite, nous nous déplaçons dans le côté frontend, et appliquons la même commande :

12. Nous devons ensuite, depuis le dossier frontend, build le code, et ce, grâce à la commande suivante : 

13. Il est dès lors possible de lancer Node.js grâce à la commande suivante ;

Où ```index.js``` est le fichier principal de Node.js

***

<details>
<summary>Détails des commandes côté Node.js - React</summary><br>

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
(7) sudo service nginx restart
```

```shell
(8a) curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
```

```shell
(8b) git clone https://github.com/Youichii/Dev-Web-III---Projet.git
```

```shell
(10) npm install
```

```shell
(11) npm install
```

```shell
(12) npm run build
```

```shell
(13) pm2 start index.js
```
</details>

## DB
Afin déployer notre code au niveau de la base de données : 

14. Il faut commencer par installer docker (c) ;

15. Après cela, il faut installer docker-compose (d)

16. Ensuite, il faut créer un directory qui accueillera toutes les données concernant la base de données ; 

17. On y crée un fichier ```docker-compose.yml``` dans lequel on va placer les informations suivantes : 

<details>
<summary>Voir plus</summary>

```shell 
version: "2"

services:

  database:
    build: .
    command: --default-authentication-plugin=mysql_native_password

    ports:
      - 3306:3306
    networks:
      interne:
          ipv4_address: 172.16.0.1
    volumes:
      - ./DB/db.sql:/data/
    environment:
      MYSQL_ROOT_PASSWORD: wtl2

    container_name: database

networks:
  interne:
      ipam:
          driver: default
          config:
              - subnet: 172.16.0.0/24
                gateway:  172.16.0.254
```
</details>


18. Ensuite, nous créons un répertoire ```DB```

19. Dans ce répertoire, on va créer le fichier ```Dockerfile```, dans lequel on place les informations suivantes : 

<details>
<summary>Voir plus</summary>

```shell 
FROM mysql:latest

COPY db.sql /docker-entrypoint-initdb.d/
```

</details>


20. Ensuite nous créons, toujours dans le répertoire DB, le fichier db.sql, dans lequel nous plaçons les informations suivantes : 

<details>
<summary>Voir plus</summary>

```shell
CREATE USER 'test'@'localhost' IDENTIFIED BY '*****';
CREATE USER 'test'@'135.125.101.212' IDENTIFIED BY '*****';

CREATE DATABASE db_chicknfish;

GRANT ALL PRIVILEGES ON db_chicknfish.*  TO 'test'@'localhost';
GRANT ALL PRIVILEGES ON db_chicknfish.*  TO 'test'@'135.125.101.212';

USE db_chicknfish;
```
</details>

Ensuite, il va être nécessaire de créer les différentes tables, ainsi que les données qui s'y trouveront.

***

<details>
<summary>Détails des commandes côté DB</summary><br>

```shell
(14) 
sudo apt-get remove docker docker-engine docker.io containerd runc

sudo apt-get install apt-transport-https ca-certificates curl gnupg lsb-release

curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/debian \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get install docker-ce docker-ce-cli containerd.io
```

```shell
(15) 
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

sudo chmod +x /usr/local/bin/docker-compose
```

```shell
(16) mkdir db
```

```shell
(18) mkdir DB
```
</details>


# Sources
(a) (https://linuxconfig.org/how-to-install-node-js-on-linux)
(b) (https://www.geeksforgeeks.org/installation-of-node-js-on-linux/)
(c) https://docs.docker.com/engine/install/debian/
(d) https://docs.docker.com/compose/install/
(e) (https://www.technipages.com/how-to-clone-a-git-repository-in-linux)


<h6>Les différentes sources utilisées peuvent être retrouvées à cette [[page-ci|https://github.com/Youichii/Dev-Web-III---Projet/wiki/Sources#manuel-dinstallation]].</h6>