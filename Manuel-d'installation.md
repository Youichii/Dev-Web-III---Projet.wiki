# Manuel d'installation

Vous retrouverez ci-dessous les différentes étapes d'installation afin de posséder les bibliothèques nécessaires au bon déployement de notre application.

## Backend - Frontend
Afin de déployer notre application au niveau du code, il est nécessaire d'installer plusieurs éléments. Vous trouverez une première partie détaillant les différents éléments à installer, et une seconde partie détaillant chaque commande nécessaire à la réalisation de l'étape. <br> 

1. Installer ```Node.js```. ([[a|https://linuxconfig.org/how-to-install-node-js-on-linux]])

2. Installer ```npm```. ([[b|https://www.geeksforgeeks.org/installation-of-node-js-on-linux/]])

3. Installer ```PM2```, qui est un gestionnaire de processus démon qui permet de gérer et maintenir l'application en ligne 24 heures sur 24, 7 jours sur 7 ([[PM2|https://pm2.keymetrics.io/]]).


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

</details>

## DB
Afin de déployer notre application au niveau de la base de données, il est nécessaire d'installer plusieurs éléments. Vous trouverez une première partie détaillant les différents éléments à installer, et une seconde partie détaillant chaque commande nécessaire à la réalisation de l'étape.

4. Installer ```docker```. ([[c|https://docs.docker.com/engine/install/debian/]])

5. Installer ```docker-compose```. ([[d|https://docs.docker.com/compose/install/]])

<details>
<summary>&emsp; Configuration des différents fichiers à modifier</summary><br>

<details>
<summary>&emsp;&emsp; /db_config/docker-compose.yml</summary><br>

```yml
version: "2"

services:

  database:
    build: ./DB/.
    command: --default-authentication-plugin=mysql_native_password

    ports:
      - 3306:3306
    networks:
      interne:
          ipv4_address: 172.16.2.4
    volumes:
      - ./DB/db.sql:/data/
    environment:
      MYSQL_ROOT_PASSWORD: *****

    container_name: database

networks:

  interne:
      ipam:
          driver: default
          config:
              - subnet: 172.16.2.0/24
                gateway:  172.16.2.254
```
</details>

<details>
<summary>&emsp;&emsp; /db_config/DB/Dockerfile</summary><br>

```shell
FROM mysql:latest

COPY db.sql /docker-entrypoint-initdb.d/
```
</details>

<details>
<summary>&emsp;&emsp; /db_config/DB/db.sql</summary><br>

```sql
CREATE USER 'ephec'@'localhost' IDENTIFIED BY '*****';
CREATE USER 'ephec'@'135.125.101.212' IDENTIFIED by '*****';

CREATE DATABASE db_chicknfish;

GRANT ALL PRIVILEGES ON db_chicknfish.*  TO 'ephec'@'localhost'; #privilèges à modifier
GRANT ALL PRIVILEGES ON db_chicknfish.*  TO 'ephec'@'135.125.101.212'; #privilèges à modifier

USE db_chicknfish;

CREATE TABLE IF NOT EXISTS `clients` (
        `IdClient` int(11) NOT NULL AUTO_INCREMENT,
        `Nom` char(50) NOT NULL,
        `Prenom` char(50) NOT NULL,
        `Rue` char(50) NOT NULL,
        `Numero` char(10) NOT NULL,
        `Zip` int(11) NOT NULL,
        `Ville` char(50) NOT NULL,
        `Anniversaire` date NOT NULL,
        `Gsm` char(15) NOT NULL,
        `Mail` char(50) NOT NULL,
        `Mdp` char(50) NOT NULL,
        `Genre` char(1) NOT NULL,
        `Newsletter` int(1) NOT NULL DEFAULT '1',
        `Statut` char(50) DEFAULT '1',
        `Couleur` char(50) DEFAULT '1',
        PRIMARY KEY (`IdClient`)
) ENGINE=InnoDB AUTO_INCREMENT=24 DEFAULT CHARSET=latin1;

CREATE TABLE IF NOT EXISTS `etat` (
        `IdEtat` char(3) NOT NULL DEFAULT '',
        `NomEtat` char(20) DEFAULT NULL,
        PRIMARY KEY (`IdEtat`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

CREATE TABLE IF NOT EXISTS `methodes` (
        `IdMethode` char(3) NOT NULL,
        `NomMethode` char(20) NOT NULL,
        PRIMARY KEY (`IdMethode`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

CREATE TABLE `categories` (
        `IdCategorie` CHAR(3) NOT NULL DEFAULT '',
        `NomCategorie` CHAR(30) NOT NULL,
        PRIMARY KEY (`IdCategorie`)
)
COLLATE='latin1_swedish_ci'
ENGINE=InnoDB
;

CREATE TABLE `menu` (
        `IdProduit` INT(11) NOT NULL AUTO_INCREMENT,
        `IdCategorie` CHAR(3) NOT NULL,
        `Produit` CHAR(50) NOT NULL,
        `Prix` DECIMAL(4,2) NOT NULL,
        `Description` CHAR(100) NULL DEFAULT NULL,
        PRIMARY KEY (`IdProduit`),
        INDEX `FK_menu_categories` (`IdCategorie`),
        CONSTRAINT `FK_menu_categories` FOREIGN KEY (`IdCategorie`) REFERENCES `categories` (`IdCategorie`)
)
COLLATE='latin1_swedish_ci'
ENGINE=InnoDB
AUTO_INCREMENT=43
;

CREATE TABLE `reservations` (
        `IdCommande` INT(11) NOT NULL AUTO_INCREMENT,
        `IdClient` INT(11) NOT NULL,
        `DateCommande` DATETIME NULL DEFAULT NULL,
        `HLivree` CHAR(10) NULL DEFAULT NULL,
        `IdMethode` CHAR(3) NULL DEFAULT NULL,
        `IdEtat` CHAR(3) NOT NULL,
        `Commentaire` VARCHAR(300) NULL DEFAULT NULL,
        `Rue` CHAR(50) NULL DEFAULT NULL,
        `Numero` CHAR(10) NULL DEFAULT NULL,
        `Zip` INT(11) NULL DEFAULT NULL,
        `Ville` CHAR(50) NULL DEFAULT NULL,
        `PayementLiquide` INT(1) NULL DEFAULT NULL,
        PRIMARY KEY (`IdCommande`),
        INDEX `FK_reservations_clients` (`IdClient`),
        INDEX `FK_reservations_etats` (`IdEtat`),
        INDEX `FK_reservations_methodes` (`IdMethode`),
        CONSTRAINT `FK_reservations_clients` FOREIGN KEY (`IdClient`) REFERENCES `clients` (`IdClient`),
        CONSTRAINT `FK_reservations_etats` FOREIGN KEY (`IdEtat`) REFERENCES `etat` (`IdEtat`),
        CONSTRAINT `FK_reservations_methodes` FOREIGN KEY (`IdMethode`) REFERENCES `methodes` (`IdMethode`)
)
COLLATE='latin1_swedish_ci'
ENGINE=InnoDB
AUTO_INCREMENT=12
;

CREATE TABLE `commandes` (
        `IdCommande` INT(11) NOT NULL,
        `IdProduit` INT(11) NOT NULL,
        `Quantite` INT(3) NOT NULL,
        INDEX `FK_commandes_menu` (`IdProduit`),
        INDEX `FK_commandes_reservations` (`IdCommande`),
        CONSTRAINT `FK_commandes_menu` FOREIGN KEY (`IdProduit`) REFERENCES `menu` (`IdProduit`),
        CONSTRAINT `FK_commandes_reservations` FOREIGN KEY (`IdCommande`) REFERENCES `reservations` (`IdCommande`)
)
COLLATE='latin1_swedish_ci'
ENGINE=InnoDB
;

CREATE TABLE `avis` (
        `IdAvis` INT(10) NOT NULL,
        `IdClient` INT(10) NOT NULL,
        `Avis` VARCHAR(1024) NOT NULL,
        INDEX `FK_avis_clients` (`IdClient`),
        CONSTRAINT `FK_avis_clients` FOREIGN KEY (`IdClient`) REFERENCES `clients` (`IdClient`)
)
COLLATE='latin1_swedish_ci'
ENGINE=InnoDB
;

CREATE TABLE `commentaires` (
        `IdCommentaire` CHAR(50) NOT NULL,
        `IdClient` INT(10) NOT NULL,
        `Commentaire` CHAR(50) NOT NULL,
        INDEX `FK_commentaires_clients` (`IdClient`),
        CONSTRAINT `FK_commentaires_clients` FOREIGN KEY (`IdClient`) REFERENCES `clients` (`IdClient`)
)
COLLATE='latin1_swedish_ci'
ENGINE=InnoDB
;

CREATE TABLE `coordonnees` (
        `Mail` CHAR(50) NULL DEFAULT NULL,
        `Rue` CHAR(50) NULL DEFAULT NULL,
        `Numero` CHAR(10) NULL DEFAULT NULL,
        `Zip` INT(6) NULL DEFAULT NULL,
        `Ville` CHAR(50) NULL DEFAULT NULL,
        `Gsm` CHAR(15) NULL DEFAULT NULL,
        `Map` VARCHAR(512) NULL DEFAULT NULL
)
COLLATE='latin1_swedish_ci'
ENGINE=InnoDB
;
```
Par soucis de sécurité, les codes d'insertion resteront privés.
</details>

</details>

***

<details>
<summary>DETAILS DES COMMANDES</summary><br>

```shell 
(4) sudo apt-get remove docker docker-engine docker.io containerd runc

(4) sudo apt-get install apt-transport-https ca-certificates curl gnupg lsb-release

(4) curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

(4) echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/debian \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

(4) sudo apt-get install docker-ce docker-ce-cli containerd.io
```

```shell
(5) sudo curl -L "https://github.com/docker/compose/releases/download/1.29.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

(5) sudo chmod +x /usr/local/bin/docker-compose
```
</details>


## Serveur web
Afin de déployer notre application au niveau du web, il est nécessaire d'installer plusieurs éléments. De plus, afin de sécuriser notre service web, nous avons mis en place HTTPS. Son implémentation débute à partir du point 8. Vous trouverez une première partie détaillant les différents éléments à installer, et une seconde partie détaillant chaque commande nécessaire à la réalisation de l'étape. <br> 

6. Installer un serveur web. Dans notre cas, nous utiliserons ```Nginx```.
<details>
<summary>&emsp; Configuration des différents fichiers à modifier</summary><br>

<details>
<summary>&emsp;&emsp; /etc/nginx/sites-available/default.conf</summary><br>

```shell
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
}
```
</details>

<details>
<summary>&emsp;&emsp; nginx.conf</summary><br>

```shell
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

</details>

7. Une fois que toute la partie installation technique est faite, il faut ensuite ???. ```Rôle de cette commande ```

8. Commencer par ```mettre à jour``` le VPS.

9. Installer ```snapd```. ([[f|https://snapcraft.io/docs/installing-snap-on-debian]])

10. S'assurer qu'on possède la ```dernière version de snapd```. ([[f|https://snapcraft.io/docs/installing-snap-on-debian]])

11. ```Supprimer Certbot``` pour s'assurer que c'est le snap qui sera utilisé et non l'installation du gestionnaire de paquets du système d'exploitation. ([[g|https://certbot.eff.org/lets-encrypt/debianbuster-nginx]])

12. Installer ```Certbot```. ([[g|https://certbot.eff.org/lets-encrypt/debianbuster-nginx]])

13. S'assurer que la ```commande Certbot peut être lancée```. ([[g|https://certbot.eff.org/lets-encrypt/debianbuster-nginx]])

14. Obtenir un ```certificat``` et faire en sorte que Certbot modifie automatiquement la configuration Nginx pour le servir, activant ainsi l'accès HTTPS en une seule étape. ([[g|https://certbot.eff.org/lets-encrypt/debianbuster-nginx]])

***

<details>
<summary>DETAILS DES COMMANDES</summary><br>

```shell
(6) sudo apt install nginx
```

```shell
(7) curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
```

```shell
(8) sudo apt update
```

```shell
(9) sudo apt install snapd
```

```shell
(10) sudo snap install core
```

```shell
(11) sudo apt-get remove certbot
```

```shell
(12) sudo snap install --classic certbot
```

```shell
(13) sudo ln -s /snap/bin/certbot /usr/bin/certbot
```

```shell
(14) sudo certbot --nginx
```

</details>


# Sources
* (a) https://linuxconfig.org/how-to-install-node-js-on-linux
* (b) https://www.geeksforgeeks.org/installation-of-node-js-on-linux/
* (c) https://docs.docker.com/engine/install/debian/
* (d) https://docs.docker.com/compose/install/
* (f) https://snapcraft.io/docs/installing-snap-on-debian
* (g) https://certbot.eff.org/lets-encrypt/debianbuster-nginx


<h6>Les différentes sources utilisées peuvent être retrouvées à cette [[page-ci|https://github.com/Youichii/Dev-Web-III---Projet/wiki/Sources#manuel-dinstallation]].</h6>