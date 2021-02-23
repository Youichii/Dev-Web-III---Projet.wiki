# Back-End

<details>
<summary>NodeJS</summary>
## NodeJS

La technologie que nous avons décidé d’utiliser pour le backend est Node.js.
Node.js est une plateforme de développement javascript (ce n’est ni un serveur, ni un framework, mais juste le langage Javascript avec des bibliothèques permettant de réaliser des actions, comme écrire sur la sortie standard, ouvrir/fermer des connexions réseau, ou encore créer un fichier). Il permet l’exécution du Javascript côté serveur. 
Node.js travaille avec l’engin v8 de Google, ce qui lui donne pas mal d’avantages.

### Avantages

> **a. Utilise Javascript**<br>
Node.js est un environnement d'exécution Javascript qui favorise les fonctionnalités open-source et multiplateformes. Étant donné qu'on a déjà codé pendant 1 année complète en Javascript, on a déjà des prérequis pour utiliser Node.js. 
>

> **b. Libraires**<br>
Node.js possède également énormément de librairies et d’outils à sa disposition, afin de laisser aux développeurs web un grand choix dans leurs créations.
> 

> **c. Vitesse**<br>
Node.js fonctionnant en V8, sa vitesse en termes de calcul est imbattable. Grâce à sa capacité à exécuter un grand nombre de processus asynchrones, il peut terminer la lecture, l’écriture ou la modification d’une base de données dans un délai plus court.
> 

> **d. Single thread non bloquant**<br>
Node.js est un système single thread non bloquant, rendant les choses rapides pour les applis qui font beaucoup de requêtes I/O (comme la connexion, l’acquisition de données, les sauvegardes (backups), le processus de transaction ou encore des applications en temps réel) car Node.js est capable de gérer énormément de requêtes en parallèle sans les faire attendre les unes par rapport aux autres.
> 

> **e. Module HTTP**<br>
Node.js possède un module qui permet le développement de serveurs HTTP, il est donc possible de se passer de serveurs webs lors du déploiement. Cela va donc être un avantage pour notre projet. dans lequel l’aspect serveur http est à prendre en compte. dans lequel le développement?
> 

> **f. Langage identique front-end back-end**<br>
L’avantage du node.js est qu’il est en Javascript. Grâce au Javascript, nous pouvons donc développer à la fois en backend et en frontend. Cela permet aux développeurs de gagner du temps et d'utiliser des librairies communes.
> 
 
### Inconvénients
 
> **a. Instabilité de l’API**<br>
L'un des principaux problèmes que les développeurs rencontrent lorsqu'ils travaillent sur Node.js est que l'interface de programmation d'application change à intervalles réguliers et ne reste pas stable.
Ces modifications engendrent parfois une incompatibilité avec la version précédente, et force alors les programmeurs à modifier la base de code existante pour la rendre compatible avec la dernière version.
> 

> **b. l’OS**<br>
Node.js possède des modules qui sont liés à l’OS, cela nécessite une adaptation pour être exécuté sur un OS différent.
> 

### Alternatives

> **a. aPHP**<br>
> 

> **b. .Net Code**<br>
possède un écosystème bien établi est mature qui se targue de disposer d’une meilleure prise en charge des processus CPU et IDE que Node.js	
En C++ 
> 

> **c. Java**<br>
Multithread (bien pour les applications avec une forte consommation de ressources CPU).
Plus indépendant que Node.js. Il peut s’exécuter sur n’importe quelle plateforme.
Mais va nécessiter plus de lignes de code et plus de fichiers qu’avec node.js<br>
> 

> **d. Python**<br>
> 

> **e. Ruby On rails**<br>
> 

### Sources

* https://www.easypartner.fr/blog/5-bonnes-raisons-dutiliser-node-js/
* https://graffersid.com/node-js-advantages-and-disadvantages/
* https://www.rlogical.com/blog/top-6-reasons-why-choose-node-js-for-web-app-development-in-2021/
* https://www.c-sharpcorner.com/article/10-reasons-node-js-is-first-choice-for-web-app-development/
* https://apprendre-a-coder.com/apprendre-node-js/
* https://makina-corpus.com/blog/metier/2014/introduction-a-nodejs
* https://fr.wikipedia.org/wiki/Node.js
* https://leblogducodeur.fr/pourquoi-apprendre-node-js-en-5-raisons/
* https://www.lemagit.fr/conseil/Nodejs-ou-NET-Core-Trois-considerations-pour-choisir-son-runtime
* https://www.apollo-formation.com/developpement/node-js-vs-java-choisir-projet.html
* https://graffersid.com/node-js-advantages-and-disadvantages/
</details>



# Framework Back-End 

<details>
<summary>Express.js</summary>
## Express.js 

### Avantages 

> **a. Aide le développeur**<br>
Il possède de nombreux cadres qui aident au développement web et API lors de l’utilisation de node.js. Il facilite les projets en mettant à disposition un générateur de projets facile à utiliser. 
> 

> **b. Compatible avec plusieurs bibliothèque**<br>
Il accepte la prise en charge d’autres bibliothèques.
> 

> **c. Compatible Node.js**<br>
Express est un framework pour le développement de serveur, minimal et flexible de Node.js. 
> 

> **d. Aide au développement**<br>
Il permet la configuration de réponses aux requêtes HTTP, définit une table de routage qui est utilisée pour effectuer différentes actions basées sur la méthode HTTP et  permet de rendre dynamique les pages HTML en passant des arguments. De plus, il fournit une couche de fonctionnalités d’application Web fondamentale et une plateforme organisée pour le codage des API. 
> 

### Inconvénients 

> Il n’y a pas d'inconvénients majeurs à ce framework à part le fait qu’il soit soit single threaded  et qui utiliser des callback enregistré qui peuvent être difficile à comprendre pour les développeurs ayants travaillé avec d’autres types de langages 
> 

### Alternatives 

> **a. Hapi. js**<br>
Framework qui a été conçu pour surmonter les inconvénients du de Express.JS. C’est un bon framework pour créer des services et des API, reconnu pour sa stabilité et sa fiabilité. 
>  

> **b. Total.Js**<br>
Framework Js qui possède des modules qui permettent une meilleure répartition du travail dans un grand projet et a une capacité de prototypage rapide mais comme Express, il donne accès à de nombreuses bibliothèques et offre une rapidité de développement au développeur. 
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

### Avantages

> **a. Rapide**<br>
L’avantage majeur est sa rapidité d’utilisation. Il permet de créer rapidement des design front end en permettant la réutilisation de ses composants dans le développement de multiples interfaces utilisateur.
> 

> **b. Facile**<br>
Il est centré sur JS, en utilisant une syntaxe spéciale appelée JSX qui permet de mélanger HTML et JavaScript.Tout en laissant le choix au développeur de toujours écrire en JavaScript simple, mais JSX est beaucoup plus facile à utiliser. Il met aussi à disposition des outils natifs qui permettent de déboguer facilement. 
> 

> **c. Stable**<br>
Implémenté par l’équipe d' Instagram et de Facebook, il a gagné en fiabilité et en stabilité. Il est aussi stable grâce à la réduction du nombre d'opérations sur le DOM ce qui a une utilité lors de la gestion de grosses DB car il ne calcule que les changements à opérer et rafraîchit uniquement les parties impactées.
> 

### Inconvénients

> **a. Incomplet**<br>
Le premier inconvénient de React est le fait que ce ne soit pas un environnement à part entière ce qui oblige le développeur à utiliser d’autres structures tels que Flux pour couvrir les couches UI. 
> 

> **b. Instable**<br>
Le second est qu’il est en constante évolution ce qui oblige les programmeurs à constamment s’actualiser sans pouvoir accéder à la documentation qui ne s’actualise pas aussi vite. 
> 

### Alternatives

> **a. InfernoJs**<br>
Alternative à react qui est plus rapide car elle utilise des objets interne qui en permettent l'optimisation cependant, à cause de la petite communauté, la demande l’aide est difficile.
>  

> **b. Preact**<br>
Il se base sur React mais avec une optimisation de la légèreté et de la précision ce qui le rend plus rapide.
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
L’interface utilisateur est très facile d’utilisation, même sans connaître beaucoup en langage SQL. Elle permet de créer/modifier des bases de données très facilement ainsi que de réaliser toutes sortes d’opérations SQL. Il existe également plusieurs fenêtres dans l’application pour visualiser les différents base de données/table que l’on possède.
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
phpMyAdmin est accompagné de beaucoup de documentation trouvable sur internet (dont le site de phpMyAdmin lui-même) mais aussi avec le livre “Mastering phpMyAdmin for Effective MySQL Management”, qui reprend toute la documentation nécessaire pour développer en SQL.
> 

### Inconvénients

> **a. Choix de base de données restreint**<br>
phpMyAdmin ne peut être utilisé qu’avec MySQL et MariaDB, les autres ne sont pas supportées.
> 

> **b.Adaptations à la technologie**<br>
phpMyAdmin ne semble pas évoluer en parallèle avec la croissance technologique standard. Dans le futur il se pourrait donc qu’il y ait des problèmes de compatibilité et/ou d’optimisation entre l’application web et le traitement des données avec phpMyAdmin mais jusqu’à présent aucun problème n’est notable.
> 

_"2Différences :_

_1) Copié/collé_

_La fonction de copié/collé pour des requêtes SQL n’est pas disponibles dans la console MySQL contrairement à phpMyAdmin_

_2) Intuitivité et flexibilité_

_Contrairement à la plupart, phpMyAdmin permet de faire pleins de requêtes (simples et complexes) à l’aide de la GUI sans forcément écrire soi-même du code SQL. De plus, lors de chaque requête, il affiche le code SQL associé afin de pouvoir l’enregistrer ou le partager"_

### Alternatives 

> **a. Navicat**<br>
Outil de gestion de base de données très puissant aussi pour Win, Mac et Linux. La GUI est aussi intuitive et compatible avec MySQL et plusieurs autres.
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
Avec cet éditeur de texte il est facile de manipuler Git. En effet il permet d’en prendre le contrôle, les commits peuvent directement être faits via l’IDE.
> 

> **d. Débogage**<br>
Il a une fonctionnalité de débogage qui permet de vérifier et d’identifier la ou les causes des erreurs. 
> 

> **e. IntelliSense**<br>
Une autre fonctionnalité intéressante est IntelliSense qui est une façon de coder et de déboguer intelliSente. 
> 

> **f. Terminal**<br>
Un de ses grands atouts est qu’il y a un terminal intégré. 
> 

> **g. Mis à jour**<br>
Pour finir, Visual Studio Code est très souvent mis à jour ce qui permet de l’actualiser et de le remettre à niveau.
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
Atom est également un IDE open source compatible avec Windows, Mac et Linux. Il supporte également Git et nous permet d’en prendre le contrôle facilement. Cependant, Atom est considéré comme un programme lent qui peut le conduire  à arrêter de fonctionner correctement.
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
