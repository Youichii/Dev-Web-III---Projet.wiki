# Sécurité serveur



# Sécurité DB

<details>
<summary>Voir plus</summary>

1. Premièrement un mot de passe fort est un priorité pour sécurisé sa base de donnée. Il a besoin d'au moins 12 caractères avec des majuscules, minuscules, caractères spéciaux (%$!?) et des nombres.

1. Mettre un limite de tentative de connexion dans le fichier my.cnf (max_connect_errors) afin de changer le nombre limite de connexions avec erreurs avant de se faire _timed out_

1. Pour éviter de subir des injections SQL, dans notre backend node.js, lorsqu'on passe des paramètres dans nos requêtes SQL, il ne faut pas utiliser ${nomVariable} mais _'?'_ et déterminer ensuite ce que chaque '?' doit être remplacé par.

1. Créer des comptes d'accès avec des privilèges minimums à la base de données 

1. Changer le port par défaut de l'accès à la DB (3306) pour éviter les attaques aléatoires

1. Si notre site est déployé en continue, il faudra également fournir un monitoring continu sur les activités de la base de données afin de tracker toutes menaces

1. Crypter les connexions à MySQL car elles ne le sont pas par défaut 

1. Créer un backup de la base de données à intervalles régulières avec la commande (_mysqldump mysql-database > databaseName-database-backup.sql_)



</details>


# Sécurité logicielle

Les applications web sont des cibles principales pour les cyberattaques. <br>
Les attaques peuvent être de plusieurs types et façons. 

<details>
<summary>Voir plus</summary><br>

Ces attaques vont dépendre des vulnérabilités qui sont les suivantes:

## Cross Site Scripting

Le Cross Site Scripting est une injection de code du coté client. L'attaque exécute des codes malveillants qui on été écrit dans la page web ou l'application. Un site présente ce type de vulnérabilité si les utilisateurs doivent entrer des données qui sont ensuite générés. Les attaques XSS se répartissent en 3 type:

* XSS permanent: utilisateur entre du JS ou HTML dans un input qui est affiché dans une page web. Ce contenu n'est pas stocké, il est directement livré par l'url.

* XSS stocké: envoie un contenu malicieux sur le serveur de l'application. Ainsi ce contenu sera renvoyé dans le navigateur.

DOM-XSS: XSS coté client


### Les risques

- Redirection (fishing)
- Vol de session/ cookies
- Actions involontaires
- Défacement de site web
- Déni de service.


### Exemples d'attaques

Lors d'un input un utilisateur malveillant peut injecter dans le champ un code dans le script qui peut être généré ensuite par le page. Il suffit de taper un code du type:
http://site-non-secure.scurity/home.go?message=<script>codeMalveillant()</script>. Ce code pourrait voler les cookies par exemple et les rediriger vers un autre serveur.

### Les solutions

- Utiliser un framework qui évite les failles XSS (ex React )
- Valider les données venant des requêtes HTTP


### Framework pour la prévention XSS

- JSX Data Binding pour gérer les événements 
- 3rd Party Librairies

### Protection

Notre frontend est écrit en Language JavaSript avec le framework React. L'architecture de code React nous prémunie déjà de quelques attaques. En effet les chaînes de caractères sont rare en React, les évènement sont gérer d'un façon plus complexe qu'en simple JavaScript. 
Cependant il existe encore des risques. Afin de s'en prévenir il faudra faire attention à :

- La validation des données entrées par les utilisateurs.
- De filtrer ces données lors des inputs en bannissant des mots-clés qui pourraient s'introduisent dans le code.
- l'échappement de caractères qui transforme des caractères tel que < en '&#60. Il existe une librairie en React pour cela qui est React Escape Outside.

## Les injections SQL

Cette faille permet aux utilisateurs malveillants d'interagir avec la base de données par une requête. Bien sûr s'en suivra une perte ou un vol de données. 

exemple: 

Si nous avons dans un code une requête du type;
SELECT idCLients from Client Where name = 'Jean' and PASSWORD = 'f02368945726d5fc2a14eb576f7276c0';

Si lors d'un input un utilisateur entre comme nom Jean';--
le suite de la requête (and PASSWORD = 'f02368945726d5fc2a14eb576f7276c0';) sera ignorer car les'--' sont un commentaire en SQL. 

Il est également possible de manipuler les cookies même si ces derniers nés sont pas accessibles aux utilisateurs. En effet les cookies peuvent contenir des données et être encodées en hexadécimal ou hachées. Si des utilisateurs malveillants découvrent le codage, ils peuvent injecter des commandes. 

### Protection

- Filtrer les données en entrée (par des fonctions de validations, des expressions rationnelles, des modules de validations, ...)
- Faire des requêtes paramètres (pour valider le type et la longueur)
- Eviter les procédures dynamiques pour éviter de tronquer les requêtes.



## Faille par force brute

Cette techniques consiste à trouver le mot de passe d'un compte en essayant toute les combinaisons possibles, hachées ou non. 

### Protection

Les techniques les plus simples et efficaces de protéger notre site contre ce type t'attaques est de:

- Masquer les pages de connexion à l'administrateur
- Ne pas utiliser des noms du types "admin"
- Limiter les tentatives de connexions en bannissant des adresse IP
- Utiliser des mots de passes les plus complexes possible afin d'augment le temps de recherche des utilisateurs malveillants. 

## Failles d'inclusion

### Faille LFI (Local File Inclusion)

Elle permet de lire le contenu des fichiers présent sur le serveur. L'inclusion étant déjà présente sur le serveur. 

### Faille RFI (Remote File Inclusion)

Elle permet d'inclure un fichier distant et d'exécuter un code, d'accéder et voler des données

## Sécurité API

Les API sont également sujet à des failles de sécurité. En effet un utilisateurs peut modifier les chemins présents dans l'URL vers un autre chemin et tomber sur des fichiers.

### Protection

Pour s'en protéger il faut 
- Désactiver la liste des répertoires du serveur et ne pas afficher les fichiers de sauvegarde. 
- Limiter l'accès à l'API

Nous pouvons utiliser la librairie ESAPI (OWASP Entreprise Security API) qui est open source et permet au programmeur d'écrire de façon à limiter les risques.

## OWASP

Pour être au courant d'autres failles le site <a href="https://owasp.org/www-project-top-ten/">OWASP</a> met les 10 vulnérabilités des applications web.

<br> Sources : (Cours Dev-WebIII- Sécurité) ([[2|https://www.acunetix.com/websitesecurity/cross-site-scripting/]]) ([[3|https://searchsecurity.techtarget.com/magazineContent/A-new-framework-for-preventing-XSS-attacks]]) ([[4|https://dev.to/spukas/preventing-xss-in-react-applications-5f5j]]) ([[5|https://www.vaadata.com/blog/fr/comment-renforcer-la-securite-de-vos-applications-web-pour-contrer-les-attaques-les-plus-courantes/]]) ([[6|https://owasp.org/www-project-enterprise-security-api/#]]) ([[7|https://www.arsouyes.org/blog/2020/31_SQL_Injection]])
</details>


# Règles légales et GDPR
Vous retrouverez ci-dessous les différentes informations quant à la recherche et à la mise en place des différents éléments pour se conformer aux règles légales et au GDPR.

<details>
<summary>Recherches</summary><br>

Il existe différents documents juridiques qu'il est nécessaire de préciser sur un site web.
Notamment : 

### Mention légale
> Les Mentions Légales informent les visiteurs d’un site internet sur de nombreux aspects. <br>
Elles sont obligatoires pour tous les sites Internet, et ce, quelle que soit l’activité du site Internet ; e-commerce, envoi d’une newsletter, diffusion d’informations, blog personnel, forum de discussion, ... . Ainsi, la loi précise que chaque site Internet doit avoir des Mentions Légales accessibles facilement pour les visiteurs. C’est-à-dire qu’un onglet Mentions Légales doit être visible sur le site Internet, sans que l’on ait besoin de le chercher. <br><br>
Les mentions légales ont une fonction protectrice pour les visiteurs des sites internet. En effet les mentions légales les informent de l’identité du propriétaire du site, des modalités d’utilisation des cookies sur le site internet et de l’utilisation des données personnelles du visiteur. <br><br>
> La lecture des mentions obligatoires des sites internet a donc un objectif multiple. Elle permet, entre autre, de :
> * Connaître l’identité de la personne derrière le site internet et donc de pouvoir le contacter en cas de litige ;  
> * Connaître l’utilisation des données liées à l’utilisateur ; 
> * Rôle psychologique pour l’utilisateur qui est rassuré sur la fiabilité et le sérieux du site internet sur lequel il se trouve. 
> 
		

### Conditions générales

##### Les Conditions Générales d'Utilisation (CGU)
> Les Conditions Générales d'Utilisation ont pour but d'informer l'utilisateur des règles de fonctionnement du site (l’objet du site, les conditions d’accès à celui-ci et ses conditions d’utilisation, sanctions potentielles en cas d’utilisation illicite, ...) sur lequel il navigue. <br>
Elles doivent indiquer qui sont les responsables du site, ainsi que leurs coordonnées de contact.<br>
Elles indiquent également les conditions nécessaires pour naviguer sur le site (l'âge de l'utilisateur, la création d'un compte ou d'un espace personnel, ...) . <br>
Ces CGU peuvent contenir la manière dont le site gère la confidentialité des éventuelles données personnelles qui sont collectées lorsque les utilisateurs naviguent sur le site, conformément aux dispositions du Règlement n° 2016/679 du Parlement européen et du Conseil (RGPD). <br>
Enfin, l'éditeur du site doit prévoir une adresse mail valide et régulièrement consultée afin de réagir promptement à tout signalement de contenu illicite sur son site.
>  

##### Conditions Générales de Vente (CGV) 
> Les Conditions Générales de Vente permettent de définir les modalités de vente des biens et services proposés par le site (conditions de paiement, conditions de livraison, éventuelle garantie, annulation de commande, ...).
Elles concernent donc tous les sites sur lesquels une activité de vente de biens ou de service intervient. <br>
Ces Conditions Générales de Vente doivent être validées manuellement par les clients afin que l'éditeur du site puisse s'assurer de leur consentement aux conditions de vente et, le cas échéant, pouvoir démontrer ce consentement. <br>
Les Conditions Générales de Vente doivent être mentionnées dans la facture que le vendeur transmet au client, avec la commande. <br>
Enfin, les CGV précisent quelles sont les modalités de contact ainsi que les coordonnées du service client, afin que le client soit en mesure de joindre le vendeur en cas de réclamation, d'erreur ou de retard de livraison. <br>
> 
		
	
### Politique confidentialité
> Une politique de confidentialité est un exposé écrit de toutes les mesures que doit prendre une entreprise ou une organisation, afin de garantir à ses clients ou utilisateurs sécurité et utilisation appropriée des données qui ont été recueillies dans le cadre de la relation commerciale. De plus, la déclaration de protection des données fournit des informations sur la manière dont ces dernières sont collectées, stockées et utilisées et si, ou comment, elles sont transmises à des tiers. <br>
Une politique de confidentialité est un contrat qui décrit comment une société retient, traite, publie et efface les données transmises par ses clients. <br>
Une politique de confidentialité devrait habituellement contenir des clauses qui décrivent comment les informations personnelles sont archivées, comment elles peuvent être utilisées, les personnes à qui elles pourraient être transmises, les mesures de protection mises en place. Dans le cas de sites web, elle devrait également indiquer si le site a recours à des cookies (voir ci-dessous).
> 	


### Politique de cookies	
> Une politique en matière de cookies est une obligation légale en vertu de la directive européenne sur les cookies.
Cette politique permet aux utilisateurs de savoir que le site web utilise des cookies, à quel effet ils sont utilisés, comment les utilisateurs peuvent modifier leurs préférences et si des tiers ont accès aux données de l'utilisateur.
La directive s'applique à tout site web ou application destiné aux citoyens de l'Union européenne ou à un site web appartenant à une entreprise de l'Union européenne. <br>
Il est donc obligatoire d'obtenir le consentement avant d'utiliser des cookies. <br>
Pour obtenir le consentement de l'utilisateur pour les cookies, il est dès lors nécessaire d'avertir ce dernier de l'utilisation de cookies lors de sa première visite sur le site web (via une bannière ou un message contextuel sur la page web).
La notification de cookies doit informer les utilisateurs que le site web utilise des cookies, ce qui constitue un consentement pour les cookies, et fournir également un lien vers la politique en matière de cookies.
>


### GDPR
> GDPR (General Data Protection Regulation), représente la protection des informations personnelles. C'est une nouvelle législation européenne entrée en vigueur le 25 mai 2018. ([[12|https://www.follow-us.eu/gdpr-to-do-list-pour-un-site-web-conforme-2/]]) <br>
Cette réglementation a pour but de moderniser et uniformiser la juridiction. Ceci tout en donnant plus de contrôle aux utilisateurs sur le traitement et la protection des données à caractère personnel. <br>
La règle s’applique pour toutes les compagnies qui collectent des informations sur des citoyens européens. <br>
Les amendes peuvent être très coûteuses si la règle n'est pas respectée. <br>
La directive européenne s’articule autour de 4 principes clés ([[11|https://cherrypulp.com/fr/gdpr-4-regles-a-suivre-pour-mettre-votre-site-aux-normes/]]) :
> * **Le consentement** <br>
Avant d’entamer toute collecte de données, le consentement doit explicitement être donné par l’utilisateur. Et celui-ci doit avoir accès à toutes les informations nécessaires à justifier son choix, telles que les finalités derrière un transfert d’information. En cas de contrôle, l’entreprise doit pouvoir justifier qu’une autorisation explicite lui a été donnée. ([[11|https://cherrypulp.com/fr/gdpr-4-regles-a-suivre-pour-mettre-votre-site-aux-normes/]])
> * **La transparence** <br>
L’entreprise doit être claire quant à ses intentions concernant les données traitées. Ces informations doivent être facilement accessibles et compréhensibles. ([[11|https://cherrypulp.com/fr/gdpr-4-regles-a-suivre-pour-mettre-votre-site-aux-normes/]])
> * **Le droit des personnes** <br>
Une personne physique peut demander à consulter les informations détenues sur elle. En cas de demande d’accès de la part d’un utilisateur, l’entreprise disposera d’un délai d’un mois maximum pour la satisfaire. De façon similaire, le droit à l’oubli, permet aux personnes de demander la suppression complète des données conservées, l’entreprise dispose également d’un délai d’un mois pour s'exécuter. Il revient aux entreprises de garantir les droits des personnes par la mise en place de mesures, d’outils et de procédés appropriés. ([[11|https://cherrypulp.com/fr/gdpr-4-regles-a-suivre-pour-mettre-votre-site-aux-normes/]])
> * **La responsabilité** <br>
Toute entreprise faisant du traitement à caractère personnel doit garantir leur bonne sécurité (anonymisation, tests d’intrusion, analyse d’impact etc), et a l’obligation d’informer ses utilisateurs en cas de violation à la sécurité des données stockées. <br>
La sécurité est un facteur à ne jamais négliger lors de la création d’un site web. Depuis le GDPR, des manquements à la mise en place d’un système solide peuvent être punis par la loi informatique et peuvent entraîner des amendes en cas d’exposition de données sensibles. ([[11|https://cherrypulp.com/fr/gdpr-4-regles-a-suivre-pour-mettre-votre-site-aux-normes/]])
>


([[1|https://www.webrankinfo.com/dossiers/droit-internet/obligations-legales-belgique]]) ([[2|https://www.cgv-pro.fr/mentions-legales-explications]]) ([[3|https://www.legalstart.fr/fiches-pratiques/relations-commerciales/mentions-legales-site-internet/#ancre1]]) ([[4|https://www.wonder.legal/fr/modele/cgu-cgv-site]]) ([[5|https://www.fredericlejeune.be/lancer-un-site-web-e-commerce-cgu-cgv-mentions-legales-privacy-statement/]]) ([[6|https://www.captaincontrat.com/articles-gestion-entreprise/charte-donnees-personnelles-site]]) ([[7|https://www.ionos.fr/digitalguide/sites-internet/droit-dinternet/politique-de-confidentialite-sur-internet/]]) ([[8|https://fr.wikipedia.org/wiki/Politique_de_confidentialit%C3%A9]]) ([[9|https://mediaserver.cnam.fr/static/mediaserver/docs/cookies/PolitiquedeCookiesUbiCast.html]]) ([[10|https://www.cookiepolicygenerator.com/cookies-policy-google-analytics/]])

</details>


<details>
<summary>Mis en place</summary><br>

Différents éléments ont pu être mis en place afin de respecter au mieux les règles légales et GDPR.

Dans un premier temps, plusieurs ```documents juridiques``` ont pu être générés grâce à des générateurs automatiques. Bien sûr, il est conseillé de faire appel à un professionnel, cependant pour le cas présent, nous avons rassemblé un ensemble d’éléments qui servent de point de départ, mais ils ne sont bien entendu pas dans leur version définitive. Les informations sont approximatives ; 

* Les **MENTIONS LEGALES** ont pu être générées grâce au site [[Générateur de Mentions Légales|https://www.generer-mentions-legales.com/download.php?ref=vsc4gp8bkt4cnlq7tankjmxjt9rqu8&e=o]], et peuvent être retrouvées dans le pied de page du site web.
* La **POLITIQUE DE CONFIDENTIALITE** a pu être générée via le site [[Privacy Policy|https://app.privacypolicies.com/]], et peut être retrouvée lors de l'inscription et également dans le pied de page du site web (la [[politique de confidentialité|https://www.privacypolicies.com/live/5b2841b7-4ad5-46a7-ac31-25ea7960e6f3]] en question).
* Les **TERMES ET CONDITIONS** ont pu être générées grâce au site [[Privacy Policy|https://app.privacypolicies.com/]], et peuvent être retrouvées lors de l'inscription (les [[termes et conditions|https://www.privacypolicies.com/live/3ed9c526-0710-45e2-9a58-ec772750de85]] en question).
* Les **CONDITIONS GENERALES D'UTILISATION** ont pu être générées grâce au site [[LegalPlace|https://www.legalplace.fr/contrats/conditions-generales-d-utilisation/]] et peuvent être retrouvées dans le pied de page du site web.
* La **POLITIQUE DE COOKIES** a pu être générée grâce au site [[Privacy Policy|https://app.privacypolicies.com/]], et peut être retrouvée dans la bannière de prévention des cookies lors de l'arrivée sur le site, également sur le pied de page du site web (la [[politique de cookies|https://www.privacypolicies.com/live/544cc1d9-8359-45cf-a543-ab63691364cf]] en question).


Dans un second temps, nous avons pu mettre en place le ```GDPR```. Voici les différents éléments mis en place afin de respecter ce dernier :

* Le premier élément mis en place est l'insertion des les liens de différentes chartes ci_dessus dans le pied de page. De plus la page ```Politique de Confidentialité``` et ```Termes et Conditions``` peut également être retrouvée lors de l'inscription. ([[12|https://www.follow-us.eu/gdpr-to-do-list-pour-un-site-web-conforme-2/]])

* De plus, avant toute navigation ou collection de cookies, le choix doit être donné à l’utilisateur de continuer avec ou sans cookies. <br>
Dans notre cas, une ```bannière de prévention de cookies``` s'affiche à l'arrivée sur le site, mais si l'utilisateur souhaite continuer sans cookies, il doit malheureusement quitter le site. Nous avons également placé la ```charte de politique de cookies``` dans la bannière de prévention, afin que l'utilisateur puisse connaitre les détails si il le souhaite. ([[a|https://cherrypulp.com/fr/gdpr-4-regles-a-suivre-pour-mettre-votre-site-aux-normes/]]) ([[12|https://www.follow-us.eu/gdpr-to-do-list-pour-un-site-web-conforme-2/]])

* Les ```Conditions Générales d'Utilisation``` possède l'adresse e-mail à laquelle les utilisateurs peuvent nous contacter, dans le cas où ils souhaitent modifier leurs données, ou les supprimer. ([[a|https://cherrypulp.com/fr/gdpr-4-regles-a-suivre-pour-mettre-votre-site-aux-normes/]]) ([[12|https://www.follow-us.eu/gdpr-to-do-list-pour-un-site-web-conforme-2/]])

* Lors de l'inscription, nous demandons également le consentement de l'utilisateur pour ```récolteur son adresse e-mail```, afin d'être autorisé à les recontacter à des fins commerciales. ([[12|https://www.follow-us.eu/gdpr-to-do-list-pour-un-site-web-conforme-2/]])

* Et enfin, la ```sécurité``` a été mise en place afin de ne pas manquer au GDPR. La principale sécurité mise en place est l'https. Pour plus de détails quant à la sécurité mise en place, je vous renvoie vers cette [[page-ci|https://github.com/Youichii/Dev-Web-III---Projet/wiki/S%C3%A9curit%C3%A9---cours-th%C3%A9orique#mettre-en-place-les-contre-mesures]]. ([[12|https://www.follow-us.eu/gdpr-to-do-list-pour-un-site-web-conforme-2/]])

</details>


# Outils pour tester la sécurité du site
Pour tester la sécurité de notre site, notre choix s'est porté sur deux applications en ligne. 

https://www.immuniweb.com/ (voir si ce site est bien)

<details>
<summary>The Mole</summary> 

The Mole est un outil automatique d'exploitation des injections SQL. C'est en fournissant un lien vulnérable ou bien une adresse valide du site ciblé que l'on pourra tester l'injection. Il va permettre de tester la sécurisation de la base de . donnée. Cet outil permet de se prémunir des attaques SQL _(SQLi (Injection SQL) est une ancienne technique où le hacker exécute le instructions SQL malveillantes pour reprendre le site Web. Il est considéré comme vulnérabilité de gravité élevée.)_

__Avantages__ : 
- Test les cookies 

Lien : https://github.com/tiankonguse/themole.git
https://www.immuniweb.com/websec
https://hub.sovy.com/

</details>


<details>
<summary>Mocha</summary>

Mocha est un framework de test JavaScript riche en fonctionnalités s'exécutant sur Node.js et dans le navigateur. Il effectue des tests asynchrones. Les tests Mocha s'exécutent en série, permettant des rapports flexibles et précis, tout en mappant les exceptions non détectées aux cas de test corrects. 


__Avantages__ : 
- Test en même temps le frontend et le backend 

              
Lien : https://github.com/mochajs/mocha.git

</details>

<h6>Toutes les sources quant au différents aspects de la sécurité peuvent être retrouvées [[ici|https://github.com/Youichii/Dev-Web-III---Projet/wiki/Sources#s%C3%A9curit%C3%A9---r%C3%A8gles-l%C3%A9gales-et-gdpr]].</h6>
