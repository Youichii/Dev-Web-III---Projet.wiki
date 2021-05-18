# Biens à protéger

* Les différentes données, que ce soit celles appartenant aux différents utilisateurs inscrits sur le site ou les données de notre client.
* L'infrastructure du site, à savoir le serveur web, la base de données, et le VPS sur lequel est hébergé notre site.
* L'application, c'est à dire le code en lui-même.


# Vulnérabilités et menaces qui en découlent

<details>

### Données

<details>
<summary>&emsp; Voir plus</summary><br>

* Déni de service
* Accès non autorisé (lecture/écriture)
</details>

### Infrastructure

<details>
<summary>&emsp; Voir plus</summary><br>
</details>

### Application

<details>
<summary>&emsp; Voir plus</summary><br>

* Attaques par injection (Buffer Overflow, SQL injection, ...)
          Cette faille permet aux utilisateurs malveillants d'interagir avec la base de données par une requête. Bien sûr s'en suivra une perte ou un vol de données.
* Authentification 
     * Brute-force ou test massif de mots de passe connus
              Cette techniques consiste à trouver le mot de passe d'un compte en essayant toute les combinaisons possibles, hachées ou non.
     * Mots de passe faibles
     * Procédure de récupération de mots de passe faibles
     * Mots de passe transmis ou stockés en clair, faiblement chiffrés ou hachés
     * Récupération d’IDs de session ou des tokens d’authentification non invalidés
* Cross Site Scripting (XSS)
     * Injection de contenu dans une page
     * Affiché/Interprété par le navigateur
      => accès à son contenu
</details>
</details>


# Risques associés à chaque menace
(Risque = probabilité d’occurrence de la menace x impact de la menace)

<details>

### Données 

<details>
<summary>&emsp; Voir plus</summary><br>

* Données inaccessibles (Disponibilité)
* Données corrompues (Intégrité)
* Données volées (Confidentialité)
</details>

### Infrastructure

<details>
<summary>&emsp; Voir plus</summary><br>
</details>

### Authentification

<details>
<summary>&emsp; Voir plus</summary><br>

* XXS
     * Redirection --> fishing
     * Vol de session/cookies
     * Actions à l’insu de la victime (envoi de messages, suppression de données)
     * Défacement de site web
     * Déni de service (ex : boucle infinie de pop-ups)
</details>
</details>


# Classer les menaces en fonction du risque 

<details>
</details>


# Contre-mesures identifiées

<details>

### Données 

<details>
<summary>&emsp; Voir plus</summary><br>

* Accès sécurisé à la DB
* Isolation / pas accessible publiquement (ni physiquement)
* Accès au serveur web via utilisateurs non privilégiés
* Firewall spécialisé
* Authentification forte
* Choix des données
* Minimiser la valeur des données accessibles au serveur web en utilisant un autre stockage plus sécurisé en complément
* Sauvegarde
* Monitoring / logging
</details>

### Infrastructure 

<details>
<summary>&emsp; Voir plus</summary><br>

* Communications en HTTPS
* Hardening du serveur (uniquement logiciels et services indispensables, Mises à jours, Systèmes de protection (Firewall, Proxys, IDS)
* Tester avec des outils adéquats, comme ps, nmap, netstat…
* Monitoring / Logs
* Réaliser des tests pour identifier les faiblesses ([[PenTesting|https://en.wikipedia.org/wiki/Penetration_test]])
</details>

### Application 

<details>
<summary>&emsp; Voir plus</summary><br>

* SQL INJECTION
     * Valider les inputs utilisateurs (par des fonctions de validations, des expressions rationnelles, des modules de validations, ...)
     * Echappement des caractères spéciaux
     * Utiliser des comptes utilisateurs SQL à accès limité

* Authentification
     * Authentification multi-facteurs
     * Ne pas utiliser de mots de passe par défaut 
     * Vérification de la complexité des mots de passe
     * Limiter le nombre de tentatives de login et les logger
     * Générer les Ids de session coté serveur de manière aléatoire avec suffisamment d’entropie, ne pas les afficher dans les URLs et les invalider après logout, inaction ou time-out. 
     * Brute-force : Les techniques les plus simples et efficaces de protéger notre site contre ce type t'attaques est de:
          Masquer les pages de connexion à l'administrateur
          Ne pas utiliser des noms du types "admin"
          Limiter les tentatives de connexions en bannissant des adresse IP
          Utiliser des mots de passes les plus complexes possible afin d'augment le temps de recherche des utilisateurs malveillants.

* XSS 
     * Utiliser un framework qui évite les failles XSS « par design »
     * Valider les données venant des requêtes HTTP
     * Voir [[OWASP|https://owasp.org/www-project-top-ten/]]
</details>
</details>


# Contre-mesures mises en place

<details><br>

* Becrypt
* React (contre XSS)
* ? dans requêtes
* Mdp 12 caractères, ...
* Https
* La génération des Ids de session coté serveur de manière aléatoire avec suffisamment d’entropie, ne pas les afficher dans les URLs et les invalider après logout, inaction ou time-out. Vérifier comment elle se fait.
* UFW ?
* Fail2Ban ?
* Permissions adéquates
* Mot de passe fort db
* Captcha ?
</details>


# Risques résiduels

<details>
</details>


# Mise en place de la maintenance
(plan de suivi, monitoring, stratégies de réaction/mitigation, ...)

<details>
</details>


# Sources 
* https://moodle.ephec.be/pluginfile.php/223622/mod_resource/content/0/securite.pdf
* https://owasp.org/www-project-top-ten/
* https://www.martinfowler.com/articles/web-security-basics.html
* https://www.esecurityplanet.com/networksecurity/6-database-security-bestpractices.html
* https://en.wikipedia.org/wiki/Penetration_test