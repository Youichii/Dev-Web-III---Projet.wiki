1. sudo apt install nodejs (https://linuxconfig.org/how-to-install-node-js-on-linux)
2. sudo apt install npm (https://www.geeksforgeeks.org/installation-of-node-js-on-linux/)
3. npm install -g nodechef-cli (https://www.nodechef.com/docs/node/deploy)
4. mkdir dev
5. git clone https://github.com/Youichii/Dev-Web-III---Projet.git (https://www.technipages.com/how-to-clone-a-git-repository-in-linux)
7. app.use(express.static(path.join(__dirname, '../frontend/build'))); (index.js)
8. rajouter quire path
9. rajouter le app.get('/', (req,res) => {
  res.sendFile(path.join(__dirname, '../frontend/build/index.html'));
});
10. "proxy": "http://localhost:3001" rajouter dans package.json frontend
11. supprimer les liens devant les http://localhost labla
6. npm run build (dans le frontend dans VS)
12. curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
13. git clone https://github.com/Youichii/Dev-Web-III---Projet.git
14. cd frontend puis npm install 
15. npm run build
16 backend npm install 
17. sudo oufw disable
18. sudo npm i pm2 -g
19? pm2 start index.js (lancer le truc en bg)
20. sudo apt install nginx (installer nginw)
21. sudo nano /etc/nginx/sites-available/default
	server {
    #root   /home/debian/react-flask-app/build;
    #server_name  coach.l1-2.ephec-ti.be;
    error_log  /etc/nginx/error.log;
    access_log  /etc/nginx/access.log;
	location / {
		proxy_pass http://localhost:5000; #whatever port your app runs on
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
22. modifier nginx.conf 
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

23. sudo useradd -s /bin/false www
24. useradd -s /bin/false www (vérifier la syntaxe)
25. sudo service nginx restart
26 default.conf 
server {
    #root   /home/debian/react-flask-app/build;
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


27. sudo service nginx status





apres chaque git :
	faire npm install (côte frontend)
	cote backend : npm install express
	
	
	
	
	
28. mkdir db
29. nano docker-compose.yml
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

30. create dockerfile
FROM mysql:latest

COPY db.sql /docker-entrypoint-initdb.d/


31. create db.sql
CREATE USER 'test'@'localhost' IDENTIFIED BY 'mdp';
CREATE USER 'test'@'135.125.101.212' IDENTIFIED BY 'mdp';


CREATE DATABASE db_chicknfish;

GRANT ALL PRIVILEGES ON db_chicknfish.*  TO 'test'@'localhost';
GRANT ALL PRIVILEGES ON db_chicknfish.*  TO 'test'@'135.125.101.212';


USE db_chicknfish;

CREATE TABLE jeux(
    id_jeu INTEGER NOT NULL AUTO_INCREMENT,
    nom_jeu CHAR(40) NOT NULL,
    prix DECIMAL(5,2) NOT NULL,
    PRIMARY KEY(id_jeu)
);

INSERT INTO jeux (nom_jeu, prix)
VALUES ("cheval en bois", 32.50)

32. installer docker 
sudo apt-get remove docker docker-engine docker.io containerd runc

sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg \
    lsb-release
	
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

echo \
  "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/debian \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
  
 sudo apt-get install docker-ce docker-ce-cli containerd.io
 
 
--> https://docs.docker.com/engine/install/debian/
 

33. installer docker-compose 
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose


sudo chmod +x /usr/local/bin/docker-compose

--> https://docs.docker.com/compose/install/