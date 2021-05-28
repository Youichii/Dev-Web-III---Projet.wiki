# Biens à protéger

* Les différentes ```données```, que ce soit celles appartenant aux différents utilisateurs inscrits sur le site ou les données de notre client.
* L'```infrastructure``` du site, à savoir le serveur web, la base de données, et le VPS sur lequel est hébergé notre site.
* L'```application```, c'est à dire le code en lui-même.


# Vulnérabilités et menaces qui en découlent

<details>
<summary>&emsp; Voir plus</summary>

### Données
* Déni de service
* Accès non autorisé (lecture/écriture)

### Infrastructure
* Au niveau des communications
* Au niveau du hardware

### Application
* Attaques par injection (Buffer Overflow, SQL injection, ...)
          Cette faille permet aux utilisateurs malveillants d'interagir avec la base de données par une requête. Bien sûr s'en suivra une perte ou un vol de données.
* Authentification 
     * Brute-force ou test massif de mots de passe connus
              Cette techniques consiste à trouver le mot de passe d'un compte en essayant toute les combinaisons possibles, hachées ou non.
     * Mots de passe faibles
     * Mots de passe transmis ou stockés en clair ou faiblement chiffrés
     * Récupération d’IDs de session ou des tokens d’authentification non invalidés
* Cross Site Scripting (XSS)
     * Injection de contenu dans une page
     * Affiché/Interprété par le navigateur
      => ce qui permet d'avoir accès à son contenu

</details>


# Risques associés à chaque menace
(Risque = probabilité d’occurrence de la menace x impact de la menace)

<details>
<summary>&emsp; Voir plus</summary>

### Données 
* Données inaccessibles (Disponibilité)
* Données corrompues (Intégrité)
* Données volées (Confidentialité)

### Infrastructure
* Au niveau de la communication, une personne tiers interceptant les communications peut voir en texte clair les informations transmises.
* Le site peut être déprécié dans le référencement sur les moteurs de recherche, si le site n'est pas sécurisé. 
* Le site peut perdre en crédibilité vis-à-vis des internautes. S’il comprend des formulaires à remplir ou des informations sensibles à transmettre, l’alerte de non sécurisé s’affichera, ce qui pourrait décourager certaines personnes.
* Risque de piratage 
* Risque de vols de données

### Authentification
* XXS
     * Redirection --> fishing
     * Vol de session/cookies
     * Actions à l’insu de la victime (envoi de messages, suppression de données)
     * Défacement de site web
     * Déni de service (ex : boucle infinie de pop-ups)

</details>


# Contre-mesures identifiées

<details>
<summary>&emsp; Voir plus</summary>

### Données 
* Accès sécurisé à la DB
* Isolation / pas accessible publiquement (ni physiquement)
* Accès au serveur web via utilisateurs non privilégiés
* Firewall spécialisé
* Authentification forte
* Choix des données
* Minimiser la valeur des données accessibles au serveur web en utilisant un autre stockage plus sécurisé en complément
* Sauvegarde
* Monitoring / logging

### Infrastructure 
* Communications en HTTPS
* Hardening du serveur (uniquement logiciels et services indispensables, Mises à jours, Systèmes de protection (Firewall, Proxys, IDS)
* Tester avec des outils adéquats, comme ps, nmap, netstat…
* Monitoring / Logs
* Réaliser des tests pour identifier les faiblesses ([[PenTesting|https://en.wikipedia.org/wiki/Penetration_test]])

### Application 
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


# Contre-mesures mises en place

<details>
<summary>&emsp; Voir plus</summary><br>

<details>
<summary>&emsp;&emsp; React</summary><br>

L'architecture du code React nous permet de nous prémunir de certaines attaques, comme le XXS. Par exemple, les chaînes de caractères sont rare en React. Les évènement sont également gérés d'un façon plus complexe qu'avec du simple JavaScript.

</details>


<details>
<summary>&emsp;&emsp; Placeholder Node.js</summary><br>

Afin de se protéger contre les injections SQL, nous utilisons des placeholders pour nos requêtes SQL. Cela consiste à mettre des "?" à la place des paramètres à rentrer, et puis de préciser ces paramètres dans une liste. Cette modification garantit que les valeurs d'entrée sont échappées, et donc empêche une attaque par injection SQL ici. ([[1|https://blog.sqreen.com/preventing-sql-injection-in-node-js-and-other-vulnerabilities/]]) <br> 
Exemple : 

```shell
app.put('/api/exemple', (req, res) => {
  const var1= req.body.var1;
  const var2= req.body.var2;
  
  const sqlInsert = 'UPDATE tableexemple SET colonne1 = ? where colonne2 = ?';
  db.query(sqlInsert, [var1, var2]);
})
```

Le premier paramètre correspond au premier point d'interrogation, et le second paramètre correspond au second point d'interrogation.

</details>


<details>
<summary>&emsp;&emsp; Mots de passe inscription</summary><br>

Lors de l'inscription, l'utilisateur doit créer un mot de passe. Afin de sécuriser au mieux, les utilisateurs doivent entrer un mot de passe de 12 caractères minimum, et qui comporte au moins une lettre minuscule, une lettre majuscule, un chiffre et un caractère spécial.

</details>


<details>
<summary>&emsp;&emsp; HTTPS</summary><br>

Afin de sécuriser au mieux notre site web, nous avons mis en place HTTPS (voir cette [[page-ci|https://github.com/Youichii/Dev-Web-III---Projet/wiki/Manuel-d'installation#serveur-web]] pour l'implémentation).

</details>


<details>
<summary>&emsp;&emsp; Connexion</summary><br>

Lors de la connexion, le moins d'informations possibles sont transmises à l'utilisateur. Il ne sait pas si c'est le mot de passe où le nom d'utilisateur qui est faux.

</details>


<details>
<summary>&emsp;&emsp; UFW</summary><br>
Nous avons également mis en place UFW, qui fournit un moyen de créer un pare-feu basé sur un hôte IPv4 ou IPv6. C'est par ce biais que nous autorisons certaines connexions, via les numéros de ports. Les ports autorisés sont le 22 (SSH) et le 443 (HTTPS), et le port interdit est le 80 (HTTP).([[2|https://doc.ubuntu-fr.org/ufw]])

<details>
<summary>&emsp;&emsp; Commandes</summary><br>

```shell
sudo apt-get install ufw
sudo ufw status
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22
sudo ufw allow 443
sudo ufw deny http
sudo ufw enable

```

</details>

</details>


<details>
<summary>&emsp;&emsp; Fail2ban </summary><br>

Nous avons également mis en place Fail2ban, qui est donc un framework de prévention contre les intrusions, dont le but est de bloquer les adresses IP inconnues qui tentent de pénétrer dans le système. Ce logiciel est recommandé, même essentiel, pour se prémunir contre toute attaque brutale contre les différents services. ([[3|https://docs.ovh.com/fr/vps/conseils-securisation-vps/#installation-de-fail2ban]])

<details>
<summary>&emsp;&emsp; Commandes</summary><br>

```shell
apt-get install fail2ban
nano /etc/fail2ban/jail.conf (modifier le fichier selon nos besoins)
/etc/init.d/fail2ban restart
```

</details>

<h6>PS : le Fail2ban était déjà installé sur le VPS grâce au cours d'Administration système et réseaux II.</h6>
</details>

<details>
<summary>&emsp;&emsp; Bcrypt</summary><br>
Nous avons également utilisé Bcrypt qui est une fonction de hachage de mot de passe. ([[4|https://en.wikipedia.org/wiki/Bcrypt]]) <br>
Nous avons utilisé un saltRounds de 10. Le saltRounds est essentiel lorsque nous hachonsz un mot de passe avec Bcrypt. Il définit le nombre d'itérations que la bibliothèque doit effectuer pour vous donner un hachage sécurisé.[[*|https://attacomsian.com/blog/nodejs-password-hashing-with-bcrypt]]. 

</details>

<details>
<summary>&emsp;&emsp; Base de données permissions</summary><br>

Un utilisateur a été créé avec les permissions adéquates, l'utilisation du root est donc évitée.
```sql
CREATE USER 'utilisateur'@'ip' IDENTIFIED BY 'mdp';
GRANT SELECT, INSERT, UPDATE, DELETE ON db_wt.*  TO 'utilisateur'@'ip';
```
</details>

<details>
<summary>&emsp;&emsp; Base de données mot de passe</summary><br>

Le mot de passe de l'utilisateur est un mot de passe très fort, ce n'est pas un mot de passe par défaut.
</details>

<details>
<summary>&emsp;&emsp; Base de données port</summary><br>

Le port par défaut de la base de données a été changé.
Cela permet d'éviter les attaques qui tentent d'attaquer de manière aléatoire les DB ouvertes sur le port par défaut, le port 3306.
</details>

<details>
<summary>&emsp;&emsp; Maximum de tentatives de connexion à la DB</summary><br>

Un maximum de ```5``` tentatives de connexion à la DB est autorisé. ([[6|https://blog.monyog.com/best-practices-to-secure-your-mysql-databases/]])
</details>

</details>

<h6>Autres sources principales : (7 - Cours sécurité ADMIN II THEORIE) ([[8|https://owasp.org/www-project-top-ten/]])</h6>


# Site testing sécurité 

<details>
<summary>&emsp; Voir plus</summary>

[Lien vers le Site ](https://www.immuniweb.com/) <br>
ImmuniWeb se distingue des autres technologies de testing car il réalise des testes automatisés en parallèle des testes manuels. A la fin, l'utilisateur reçoit un rapport détaillé comprenant les risques et les faiblesses détectées. Il garentit zéro érreur grâce à sa double vérifivation. C'est un outil peu cher et efficace. ([[5|https://www.soluxions-magazine.com/tests-de-penetration-web-a-la-demande-chez-telecom-luxembourg-2/#:~:text=En%20permettant%20la%20r%C3%A9alisation%20de,est%20livr%C3%A9%20%C3%A0%20l'utilisateur.]])

<h6>Autres sources principales : ([[9|https://www.martinfowler.com/articles/web-security-basics.html]]) ([[10|https://en.wikipedia.org/wiki/Penetration_test]])</h6>

</details>


<h6>Toutes les sources concernant l'analyse de la sécurité peut être retrouvées [[ici|https://github.com/Youichii/Dev-Web-III---Projet/wiki/Sources#s%C3%A9curit%C3%A9]]</h6>