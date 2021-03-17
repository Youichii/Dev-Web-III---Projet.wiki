# Back-End

<details>
<summary>NodeJS</summary>

## NodeJS

La technologie que nous avons décidé d’utiliser pour le backend est Node.js.
Node.js est une plateforme de développement javascript (ce n’est pas un serveur, mais juste le langage Javascript avec des bibliothèques permettant de réaliser des actions, comme écrire sur la sortie standard, ouvrir/fermer des connexions réseau, ou encore créer un fichier). Il permet l’exécution du Javascript côté serveur. 
Node.js travaille avec l’engin v8 de Google ([[20|https://nodejs.dev/learn/the-v8-javascript-engine]]), ce qui lui donne pas mal d’avantages. ([[2|https://graffersid.com/node-js-advantages-and-disadvantages/]])

### Avantages

> **a. Utilise Javascript**<br>
Node.js est un environnement d'exécution Javascript qui favorise les fonctionnalités open-source et multiplateformes. Étant donné qu'on a déjà codé pendant 1 année complète en Javascript, on a déjà des prérequis pour utiliser Node.js. ([[2|https://graffersid.com/node-js-advantages-and-disadvantages/]])
>

> **b. Libraires**<br>
Node.js possède également énormément de librairies et d’outils à sa disposition, afin de laisser aux développeurs web un grand choix dans leurs créations. ([[2|https://graffersid.com/node-js-advantages-and-disadvantages/]])
> 

> **c. Vitesse**<br>
Node.js fonctionnant en V8, sa vitesse en termes de calcul est imbattable. Grâce à sa capacité à exécuter un grand nombre de processus asynchrones, il peut terminer la lecture, l’écriture ou la modification d’une base de données dans un délai plus court. ([[4|https://www.c-sharpcorner.com/article/10-reasons-node-js-is-first-choice-for-web-app-development/]])
> 

> **d. Single thread non bloquant**<br>
Node.js est un système single thread non bloquant, rendant les choses rapides pour les applis qui font beaucoup de requêtes I/O (comme la connexion, l’acquisition de données, les sauvegardes (backups), le processus de transaction ou encore des applications en temps réel) car Node.js est capable de gérer énormément de requêtes en parallèle sans les faire attendre les unes par rapport aux autres. ([[5|https://apprendre-a-coder.com/apprendre-node-js/]])
> 

> **e. Module HTTP**<br>
Node.js possède un module qui permet le développement de serveurs HTTP, il est donc possible de se passer de serveurs webs lors du déploiement. Cela va donc être un avantage pour notre projet. dans lequel l’aspect serveur http est à prendre en compte. dans lequel le développement? ([[7|https://fr.wikipedia.org/wiki/Node.js]])
> 

> **f. Langage identique front-end back-end**<br>
L’avantage du node.js est qu’il est en Javascript. Grâce au Javascript, nous pouvons donc développer à la fois en backend et en frontend. Cela permet aux développeurs de gagner du temps et d'utiliser des librairies communes. ([[2|https://graffersid.com/node-js-advantages-and-disadvantages/]])
> 
 
### Inconvénients
 
> **a. Instabilité de l’API**<br>
L'un des principaux problèmes que les développeurs rencontrent lorsqu'ils travaillent sur Node.js est que l'interface de programmation d'application change à intervalles réguliers et ne reste pas stable.
Ces modifications engendrent parfois une incompatibilité avec la version précédente, et force alors les programmeurs à modifier la base de code existante pour la rendre compatible avec la dernière version. ([[2|https://graffersid.com/node-js-advantages-and-disadvantages/]])
> 

> **b. l’OS**<br>
Node.js possède des modules qui sont liés à l’OS, cela nécessite une adaptation pour être exécuté sur un OS différent. ([[10|https://www.apollo-formation.com/developpement/node-js-vs-java-choisir-projet.html]])
> 

### Alternatives

<details>
<summary>a. PHP + frameworks</summary>

**PHP** est un langage de script à usage général qui a été conçu pour le développement web. Il travaille en synchrone, contrairement à Node.js. Il est également plus simple à utiliser car il nécessite moins de code.
PHP est conseillé pour les applications dans lesquelles le client n’a pas une forte interaction avec le serveur, or ce n'est pas notre cas. ([[22|https://esokia.com/fr/blog/nodejs-vs-php-que-devez-vous-choisir]]) <br>
Il existe plusieurs frameworks lié à PHP :

>**Symfony** a été lancé en 2005, ce qu'il fait qu'il est devenu un cadre PHP bien étable et fiable. Symfony possède des processus de test, ce qui permet de faire gagner du temps au développeur. Mais Symfony manque de fonctionnalités importantes, et la documentation maque parfois d'explications. ([[12|https://www.courseya.com/blog/what-is-symfony-6-reasons-to-choose-this-framework/#6-reasons-to-choose-symfony-for-your-next-project:]])([[13|https://sapient.pro/blog/symfony-pros-and-cons-and-examples-of-projects/]])
>

>**Laravel** est un framework PHP open-source polyvalent. Il fournit une riche collection de fonctionnalités. Il élimine la nécssité d'écrire des codes HTML simples, basés sur le modèle MVC, deplus il facilite les tests rapides et l'automatisation grâce à une fonctionnalité d'injection de dépendance. Mais Laravel est très lent, et les programmeurs doivent d'abord être professionnels en PHP avant d'opérer sur Laravel. ([[14|https://codersera.com/blog/laravel-vs-node-js-which-one-is-better/]])
>
</details>

<details>
<summary>b. Python + frameworks</summary>

**Python** est un langage de programmation. Il est plus lent car il à flux unique, contrairement à Node.JS, et les requêtes sont traitées plus lentement. Mais Python prend moins de temps pour résoudre les erreurs et les bugs. Python est plus adapté pour les gros projets, mais si on développe pour une petite entreprise, le Node.js est plus qualifié. ([[21|https://www.mindinventory.com/blog/python-vs-node-js/]])<br>
Il existe plusieurs frameworks lié à Python :

>**Django** inclut la prévention d'attaques courantes , il possède également des bibliothèques externes. Il permet également de créer facilement des API. Il dispose de capacités de calcul et de statistiques haut de gamme. Mais si l'architecture est mal conçue, le site web peut devenir très lent. Django n'est pas approprié pour les petits projets, car son objectif premier est d'accélérer le développement de très grands pojets. De plus, Django ne permet pas aux processus individuels de traiter plusieurs requêtes. Donc il faut trouver d'autres approches pour pour traiter plusieurs requêtes à la fois de manière efficace et rapide. ([[15|https://www.netguru.com/blog/django-pros-and-cons]])
([[16|https://codecondo.com/pros-cons-of-django-framework/]])
([[17|https://blog.eduonix.com/software-development/pros-and-cons-of-django-framework/]])

>

>**Flask** est facile à comprendre, cela permet donc au développeur de naviguer et de créer l'application facilement. Il est très flexible. Il permet également de faire des tests unitaires plus facilement grâce à son support intégré. Mais Flask possède une source unique, ce qui signifie qu'il traitera chaque demande à tour de rôle. Cela le rend donc assez lent. De plus, il possède peu d'outils, il faudra donc en construire soi même. ([[18|https://dev.to/detimo/python-flask-pros-and-cons-1mlo]])([[19|https://www.quora.com/What-are-the-advantages-and-disadvantages-of-using-Flask-as-a-web-framework?share=1]])
>
</details>

<details>
<summary>c. Ruby On rails</summary>

L'un des principaux avantages de **Ruby On Rails** est qu'il est facile à apprendre. Il est rapide et simple de créer une application sur Ruby on Rails. Mais il est beaucoup plus lent que Node.js, et également moins flexible. ([[11|https://jelvix.com/blog/ruby-on-rails-vs-node-js]])
</details>

<h6>Les sources peuvent être retrouvées ([[ici|https://github.com/Youichii/Dev-Web-III---Projet/wiki/Sources#sources-pour-les-analyses-de-nodejs-et-de-ses-alternatives]])</h6>

</details>


***


<details>
<summary>Express.js</summary>

## Express.js 

ExpressJs est le framework standard utilisé pour construire des applications web basées sur Node.js. 

### Avantages 

> **a. Aide le développeur**<br>
Il possède de nombreux cadres qui aident au développement web et API lors de l’utilisation de Node.js. Il facilite les projets en mettant à disposition un générateur de projets facile à utiliser. 
> 

> **b. Compatible avec plusieurs bibliothèques**<br>
Il accepte la prise en charge d’autres bibliothèques.
> 

> **c. Compatible Node.js**<br>
Selon le site expressjs.com, Express est un framework pour le développement de serveur, minimal et flexible de Node.js. 
> 

> **d. Aide au développement**<br>
Il permet la configuration de réponses aux requêtes HTTP, définit une table de routage qui est utilisée pour effectuer différentes actions basées sur la méthode HTTP et permet de rendre dynamique les pages HTML en passant des arguments. De plus, il fournit une couche de fonctionnalités d’application Web fondamentale et une plateforme organisée pour le codage des API. 
> 

### Inconvénients 

> Il n’y a pas d'inconvénient majeur à ce framework, à part le fait qu’il soit soit single threaded et qui utilise des callback enregistrés qui peuvent être difficile à comprendre pour les développeurs ayants travaillé avec d’autres types de langage.
> 

### Alternatives 

> **a. Hapi.js**<br>
Hapi.js est un framework qui a été conçu pour surmonter les inconvénients de Express.js. C’est un bon framework pour créer des services et des API, reconnu pour sa stabilité et sa fiabilité. 
>  

> **b. Total.Js**<br>
Total.Js est un framework JS qui possède des modules qui permettent une meilleure répartition du travail dans un grand projet et a une capacité de prototypage rapide. Mais comme Express, il donne accès à de nombreuses bibliothèques et offre une rapidité de développement au développeur. 
> 
 
### Sources 

* https://www.tutorialspoint.com/nodejs/nodejs_express_framework.htm
* https://expressjs.com
* https://geekflare.com/fr/nodejs-frameworks/
* https://apiko.com/blog/express-mobile-app-development/
</details>



# Framework Front-End

<details>
<summary>React</summary>

## React

React est un framework front-end qui facilite la création d'interfaces utilisateurs interactives. 

### Avantages

> **a. Rapide**<br>
L’avantage majeur est sa rapidité d’utilisation. Il permet de créer rapidement des design frontend en permettant la réutilisation de ses composants dans le développement de multiples interfaces utilisateur.
> 

> **b. Facile**<br>
Il est centré sur JS, en utilisant une syntaxe spéciale, appelée JSX, qui permet de mélanger HTML et JavaScript, tout en laissant le choix au développeur de toujours écrire en JavaScript simple. Mais JSX est beaucoup plus facile à utiliser. React met également à disposition des outils natifs qui permettent de déboguer facilement. 
> 

> **c. Stable**<br>
Implémenté par l’équipe d'Instagram et de Facebook, il a gagné en fiabilité et en stabilité. Il est aussi stable grâce à la réduction du nombre d'opérations sur le DOM, ce qui a une utilité lors de la gestion de grosses DB, car il ne calcule que les changements à opérer et rafraîchit uniquement les parties impactées.
> 

### Inconvénients

> **a. Incomplet**<br>
Le premier inconvénient de React est le fait que ce ne soit pas un environnement à part entière, ce qui oblige le développeur à utiliser d’autres structures telles que Flux pour couvrir les couches UI. 
> 

> **b. Instable**<br>
Le second inconcénient est qu’il est en constante évolution, ce qui oblige les programmeurs à constamment s’actualiser sans pouvoir accéder à la documentation qui ne s’actualise pas aussi rapidement. 
> 

### Alternatives

> **a. InfernoJs**<br>
InfernoJs est une alternative à React, qui est plus rapide car elle utilise des objets internes qui en permettent l'optimisation. Cependant, à cause de la petite communauté, la demande d’aide est plus difficile.
>  

> **b. Preact**<br>
Preact se base sur React mais avec une optimisation de la légèreté et de la précision, ce qui le rend plus rapide.
> 
> **c. Angular**<br> 
Angular est le framework officiel de javascript qui offre des conceptions prêtes à l’emploi par opposition à React qui est une librairie. Il possède une large documentation ainsi qu’une grande communauté ce qui permet d’avoir rapidement des réponses aux questions ce qui n’est pas forcement le cas de React. Par contre lorsque Angular utilise une syntaxe compliqué qui rend la saisie très performante, React est beaucoup plus simple en ne demandant principalement que des bases de HTML. Angular contient directement tout ce qu’il faut pour faire une application alors que React n’offre que certains outils. 
>
> **d.Vue**<br> 
Vue est aussi un framework javascript par opposition a React qui est une librairie. Comme React, il ne charge que ce qui a changé dans la page ce qui économise du temps et des ressources, apport beaucoup de librairies ce qui facilite le travail du développer. La plus grande différence réside dans le fait que lorsque Vue se base uniquement sur du HTML, React combine à la fois HTML et CSS dans le javascript. 
> 

### Sources

* https://www.resourcifi.com/blog/learn-advantages-disadvantages-reactjs/
* https://www.computertechreviews.com/advantages-of-using-react/
* https://www.javatpoint.com/pros-and-cons-of-react
* https://www.bacancytechnology.com/blog/best-react-js-alternatives
* https://www.smooth-code.com/articles/pourquoi-react-est-il-si-populaire
* https://www.ocsigroup.fr/blog/reactjs-vs-angular-quel-est-le-meilleur
* https://ibracilinks.com/blog/quest-ce-que-reactjs-et-pourquoi-devrions-nous-utiliser-reactjs
</details>



# Base de données

<details>
<summary>phpMyAdmin</summary>

## phpMyAdmin

phpMyAdmin est un logiciel écrit en PHP. Son but est de gérer l’administration de MySQL sur le web. 

### Avantages

> **a. Interface utilisateur**<br>
L’interface utilisateur est très facile d’utilisation, même sans s'y connaître beaucoup en langage SQL. Elle permet de créer/modifier des bases de données très facilement, ainsi que de réaliser toutes sortes d’opérations SQL. Il existe également plusieurs fenêtres dans l’application pour visualiser les différents base de données/tables que l’on possède.
> 

> **b. Outil base de données - serveur**<br>
phpMyAdmin est un outil permettant de réaliser une connexion entre un serveur et une base de données. Écrit en PHP, il permet de fonctionner avec des interfaces web costaudes.
> 

> **c. Léger**<br>
phpMyAdmin n’aura comme coût en ressources que ce qu’il faudra pour la gestion de la base de données, rien d’autre.
> 

> **d. Flexibilité**<br>
Il prend en charge la majorité des formats de fichiers les plus couramment utilisés.
> 

> **e. Test de commandes**<br>
On peut facilement tester des commandes dans l’interface de phpMyAdmin.
> 

> **f.Documentation**<br>
phpMyAdmin est accompagné de beaucoup de documentation trouvable sur internet (dont le site de phpMyAdmin lui-même), mais aussi avec le livre “Mastering phpMyAdmin for Effective MySQL Management”, qui reprend toute la documentation nécessaire pour développer en SQL.
> 

### Inconvénients

> **a. Choix de base de données restreint**<br>
phpMyAdmin ne peut être utilisé qu’avec MySQL et MariaDB, les autres BDD ne sont pas supportées.
> 

> **b.Adaptations à la technologie**<br>
phpMyAdmin ne semble pas évoluer en parallèle avec la croissance technologique standard. Dans le futur, il se pourrait donc qu’il y ait des problèmes de compatibilité et/ou d’optimisation entre l’application web et le traitement des données avec phpMyAdmin, mais jusqu’à présent aucun problème n’est notable.
> 

### Différences

> **a. Copié/collé**<br>
La fonction de copié/collé pour des requêtes SQL n’est pas disponibles dans la console MySQL contrairement à phpMyAdmin
>

> **b. Intuitivité et flexibilité**<br>
Contrairement à la plupart, phpMyAdmin permet de faire pleins de requêtes (simples et complexes) à l’aide de la GUI sans forcément écrire soi-même du code SQL. De plus, lors de chaque requête, il affiche le code SQL associé afin de pouvoir l’enregistrer ou le partager.
>

### Alternatives 

> **a. Navicat**<br>
Navicat est un outil de gestion de base de données très puissant aussi pour Win, Mac et Linux. La GUI est aussi intuitive et compatible avec MySQL et plusieurs autres.
> 

> **b. MySQL Server**<br>
Le logiciel MySQL est très rapide, multi-thread et est un serveur SQL robuste. Plutôt conçu pour les système avec beaucoup de demandes et pour le déploiement de logiciel en masse
> 

### Sources 

* https://www.educba.com/what-is-phpmyadmin/
* https://stackshare.io/phpmyadmin
* https://www.phpmyadmin.net/
* https://docs.phpmyadmin.net/en/latest/intro.html
</details>


***


<details>
<summary>MySQL</summary>

## MySQL 

MySQL est un serveur de base de données relationnelle développé et supporté par Oracle. 

### Avantage

>**a. Base de donnée relationnelle**<br>
Dans notre cas utiliser une base de donné relationnelle est un avantage car elle assure l’unicité des données. Sa gestion est facile grâce à son organisation par table ce qui assure une maintenance rapide
>
>**b. Portabilité**<br>
MySQL tourne sur plusieurs systèmes tels que Unix, Windows, Linux ou OS. 
>
>**c. Connexion Sécurisé**<br>
MySQL possède un système de sécurité permettant de restreindre l’accès aux personnes et aux machines pouvant accéder aux différentes bases. 
>
>**d. Open Source**<br>
Grâce aux sources fournies, il est possible d’améliorer mySQL
>
### Inconvénients 

>**a. Open Source PARTIEL**<br>
Bien que le support soit open source ce qui représente un avantage, car appartenant à Oracle, il faut payer pour avoir une assistance.  Ce qui restreint l’assistance communautaire et les implémentations. 
>
>**b. Différent de SQL standard**<br>
MySQL ne prend en pas en compte certaines fonctionnalités de SQL et possède des extensions qui ne répondent pas aux normes de SQL. Dans notre cas ce n’est pas un gros problème pour de petites applications web. 
>
>**c. Evolution**<br> 
 MySQL n’a pas été prévu pour des évolutions rapides et infinies. Ce qui fait que des applications comme Facebook ou Twitter ne peuvent pas l’utiliser avec leurs millions de requêtes chaque jours. Ce qui n’est pas le cas d’une petite application web. 
>
### Comparaison 
>**a. Maria DB**<br>
Créé par le même développeur que MySQL qui a déjà conquis de grands domaines tel que Google, Facebook ou encore Wikipédia. D’un point de vue sécurité, Maria DB reprend le principe de MySQL en l’améliorant avec les correctifs de sécurités. Une grosse mise à jour est disponible tous les neuf mois et de plus petites tous les mois. Il contient aussi plus de stockage et une optimisation des serveurs et des patchs.
>
>**b. PostgreSQL**<br> 
En développement constant depuis 15 ans, elle répond aux propriétés Atomicité Cohérence Isolation Durabilité. Il est personnalisable à l’extrême à la fois dans le type de données et dans les requêtes associés. Par rapport à MySQL, il possède plus de fonctionnalités tels que des tables d’héritages ou des systèmes de règles. Il gère des procédures dans plusieurs langages de programmations. 

### Sources 

* https://www.capterra.fr/blog/426/mysql-3-excellentes-alternatives
* http://igm.univ-mlv.fr/~dr/XPOSE2000/FcollinMySQL/mySQLindex_fichiers/presentation.htm
* https://www.oracle.com/fr/database/base-de-donnees-relationnelle-definition.html
* https://php.developpez.com/actu/4161/Avantages-et-inconvenients-de-PHPplusMySQL-contre-AccessplusSQLServer/
* https://fr.wikipedia.org/wiki/MySQL
* https://www.mysql.com/fr/why-mysql/?main=1&topic=12&type=22&lang=fr
</details>


***


<details>
<summary>Types de BD</summary>

## SQL

Les bases de données dites SQL (Structured Query Language) sont des bases de données relationnelles. Elles sont basées sur des tables avec n lignes et colonnes. Elles ont un schéma prédéfini. 
L'évolution de ce type de BD se fait verticalement (on ajoute des lignes ou des entrées). La manière de stocker des données est structurée. Elles sont manipulées par le langage SQL. 
Des exemples de bases de données SQL ou relationnelles; MySql, Sybase, Oracle,..


## NoSQL

Les bases de données dites noSQL sont non relationnelles. Elles sont basées sur des paires-clé-valeur avec des documents, des graphiques, des images, etc. Il n'y a donc pas de schéma prédéfini. 
Son évolution se fait horizontalement. Sa manipulation est comme une collecte de document avec l'utilisation de UnQL (Unstructured Query Language) et sa syntaxe peut varier d'une base de données à une autre. 
Dss exemples de base de données noSQL; Hbase

## Choix du type de la base de donnée

Pour notre projet nous aurons besoin d'une base de données structurée afin de stocker les données des clients du restaurant, mais également leur "interaction" avec le menu. Nous aurons donc besoin de différentes tables reliées entre elles. De plus nous aurons également besoin de manipuler les données afin d'en ajouter ou d'en supprimer des tables. C'est pourquoi nous partons sur le modèle d'une base de données SQL et donc relationnelle. 

## Sources
https://waytolearnx.com/2019/03/difference-entre-sql-et-nosql.html

https://www.upwork.com/resources/sql-vs-nosql-databases-whats-the-difference?vt_cmp=11384804789&vt_adg=113089129402&vt_src=google&vt_kw=&vt_device=c&utm_source=google&utm_campaign=11384804789&utm_medium=paidsearch&gclid=Cj0KCQjwrsGCBhD1ARIsALILBYoniIR_hPA0foDpeWLZOk9Ze1Ztd2CnWjVkkC4FI1ay_1QBtTCDSKoaArXtEALw_wcB

https://www.cartelis.com/blog/choix-base-de-donnees/

http://www.arcadedatabase.com
</details>


# IDE

<details>
<summary>Visual Studio Code</summary>

## Visual Studio Code 

### Avantages

> **a. Compatible et open source**<br>
Visual Studio Code est un éditeur de code compatible avec Windows, Mac et Linux. Comme il est open source, il est accessible à tous les développeurs débutants ou non. 
> 

> **b. Tous les langages**<br>
De plus, Visual Studio Code supporte presque tous les langages informatiques grâce à ses nombreuses extensions sous forme de plugs -in. 
> 

> **c. Git**<br>
Avec cet éditeur de texte, il est facile de manipuler Git. En effet, il permet d’en prendre le contrôle, les commits peuvent directement être fait via l’IDE.
> 

> **d. Débogage**<br>
Il a une fonctionnalité de débogage qui permet de vérifier et d’identifier la ou les cause(s) des erreurs. 
> 

> **e. IntelliSense**<br>
Une autre fonctionnalité intéressante est IntelliSense, qui est une façon de coder et de déboguer IntelliSente. 
> 

> **f. Terminal**<br>
Un de ses grands atouts est qu’il y a un terminal intégré. 
> 

> **g. Mis à jour**<br>
Pour finir, Visual Studio Code est très souvent mis à jour, ce qui permet de l’actualiser et de le remettre à niveau.
> 

### Inconvénients 

> **a. Lent**<br>
Visual Studio Code reste, comparé aux autres, un peu lent au démarrage surtout si l’on souhaite ouvrir des fichiers volumineux. 
> 

> **b. Trop d’options**<br>
Un autre désavantage est qu’il possède énormément d’options qu’on pourrait s’y perdre surtout au début. 
> 

> **c. Consomme**<br>
Également, si vous utilisez un ordinateur portable, la batterie de ce dernier pourrait très vite se vider lorsque l’IDE est lancé. 
> 

### Alternatives

> **a. Atom**<br>
Atom est également un IDE open source compatible avec Windows, Mac et Linux. Il supporte également Git et nous permet d’en prendre le contrôle facilement. Cependant, Atom est considéré comme un programme lent qui peut le conduire à arrêter de fonctionner correctement.
> 

> **b. Sublim Text**<br>
C’est un autre éditeur de texte. Son plus gros souci c’est qu’il n’a pas de débogage inclus. 
> 

### Sources

* https://openclassrooms.com/fr/courses/5641796-adoptez-visual-studio-comme-environnement-de-developpement/6140251-decouvrez-les-avantages-dun-ide-complet
* https://fr.quora.com/Que-pensent-les-d%C3%A9veloppeurs-de-Visual-Studio-Code
* https://fr.capterra.be/reviews/186634/visual-studio-code
* https://stackshare.io/visual-studio-code
</details>
