# SECURITE

<details>

<summary>Sécurité serveur </summary>

</details>

<details>

<summary>Sécurité DB </summary>

</details>

<details>
<summary>Sécurité logicielle</summary></br>

## Cross Site Scripting

Lorsqu'on injecte du contenu dans une page on donne accès à son contenu car elle est interprétée par la navigateur. 

### Les risques

- Redirection (fishing)
- Vol de session/ cookies
- Actions involontaires
- Défacement de site web
- Déni de service.

XSS permanent: utilisateur entre du JS ou HTML dans un input qui est affiché dans une page web
XSS stocké: données sont stockées sur un serveur et afficheées
DOM-XSS: XSS coté client

### Les solutions

- Utiliser un framework qui évite les failles XSS (ex React )
- Valider les données venant des requêtes HTTP
- OWASP



## Librairies 
## Sources

Cours Dev-WebIII- Sécurité

</details>


<details>
<summary>Analyse de la sécurtié</summary

## 1.Types de bien à protéger

## 2.Les menaces

## 3. Les risques associés aux menaces 

Risque = probabilité d'occurence de la menace x impact de la menace

## 4. Classement des menaces en fonction du risque

## 5. Les contre-mesures

## 6.Mise en place des contre-mesures

## 7.Risques résiduels

## 8. Maintenance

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
La lecture des mentions obligatoires des sites internet a donc un objectif multiple. Elle permet de :
> * connaître l’identité de la personne derrière le site internet et donc de pouvoir le contacter en cas de litige ;  
> * connaître l’utilisation des données liées à l’utilisateur ; 
> * elles ont également un rôle psychologique pour l’utilisateur qui est rassuré sur la fiabilité et le sérieux du site internet sur lequel il se trouve. 
> 
		

### Conditions générales

##### Les Conditions Générales d'Utilisation (CGU)
> Les Conditions Générales d'Utilisation ont pour but d'informer l'utilisateur des règles de fonctionnement du site (l’objet de votre site, les conditions d’accès à celui-ci et ses conditions d’utilisation, sanctions potentielles en cas d’utilisation illicite) sur lequel il navigue. <br>
Elles doivent indiquer qui sont les responsables du site, ainsi que leurs coordonnées de contact.<br>
Elles indiquent également les conditions nécessaires pour naviguer sur le site (l'âge de l'utilisateur, la création d'un compte ou d'un espace personnel, ...) . <br>
Ces Conditions Générales d'Utilisation peuvent contenir la manière dont le site gère la confidentialité des éventuelles données personnelles qui sont collectées lorsque les utilisateurs naviguent sur le site, conformément aux dispositions du Règlement n° 2016/679 du Parlement européen et du Conseil (RGPD). <br>
Enfin, l'éditeur du site doit prévoir une adresse mail valide et régulièrement consultée afin de réagir promptement à tout signalement de contenu illicite sur son site.
>  

##### Conditions Générales de Vente (CGV) 
> Les Conditions Générales de Vente (CGV) permettent de définir les modalités de vente des biens et services proposés par le site (conditions de paiement, conditions de livraison, éventuelle garantie, annulation de commande, ...).
Elles concernent donc tous les sites sur lesquels une activité de vente de biens ou de service intervient. <br>
Ces Conditions Générales de Vente doivent être validées manuellement par les clients afin que l'éditeur du site puisse s'assurer de leur consentement aux conditions de vente et, le cas échéant, pouvoir démontrer ce consentement. <br>
Les Conditions Générales de Vente doivent être mentionnées dans la facture que le vendeur transmet au client, avec la commande. <br>
Enfin, les Conditions Générales de Vente précisent quelles sont les modalités de contact ainsi que les coordonnées du service client, afin que le Client soit en mesure de joindre le vendeur en cas de réclamation, d'erreur ou de retard de livraison. <br>
> 
		
	
### Politique confidentialité
> Une politique de confidentialité est un exposé écrit de toutes les mesures que doit prendre une entreprise ou une organisation, afin de garantir à ses clients ou utilisateurs sécurité et utilisation appropriée des données qui ont été recueillies dans le cadre de la relation commerciale. De plus, la déclaration de protection des données fournit des informations sur la manière dont ces dernières sont collectées, stockées et utilisées et si, ou comment, elles sont transmises à des tiers. <br>
Une politique de confidentialité est un contrat qui décrit comment une société retient, traite, publie et efface les données transmises par ses clients. <br>
Une politique de confidentialité devrait habituellement contenir des clauses qui décrivent comment les informations personnelles sont archivées, comment elles peuvent être utilisées, les personnes à qui elles pourraient être transmises, les mesures de protection mises en place. Dans le cas de sites web, elle devrait également indiquer si le site a recours à des cookies (voir ci-dessous).
> 	


### Collecte de données
> à remplir
> 	


### Politique de cookies	
> Une politique en matière de cookies est une obligation légale en vertu de la directive européenne sur les cookies.
Cette politique permet aux utilisateurs de savoir que votre site web utilise des cookies, pourquoi vous les utilisez, comment les utilisateurs peuvent modifier leurs préférences et si des tiers ont accès aux données de l'utilisateur.
La directive s'applique à tout site web ou application destiné aux citoyens de l'Union européenne ou à un site web appartenant à une entreprise de l'Union européenne. <br>
En vertu de cette directive, il est obligatoire de fournir une méthode d'exclusion, d'obtenir le consentement avant d'utiliser des cookies, d'informer vos utilisateurs de votre utilisation des cookies et de la manière dont ils sont utilisés. <br>
Pour obtenir le consentement pour l'utilisateur de cookies, il est donc nécessaire d'avertir l'utilisateur de l'utilisation de cookies lors de sa première visite sur votre site web.
La meilleure façon d'obtenir le consentement est d'inclure une bannière ou un message contextuel sur votre page web.
Votre notification de cookies doit informer les utilisateurs que vous utilisez des cookies, ce qui constitue un consentement pour les cookies, et fournir > également un lien vers votre politique en matière de cookies.

</details>


<details>
<summary>Mis en place</summary>
</details>

* https://www.webrankinfo.com/dossiers/droit-internet/obligations-legales-belgique (belgique - france)
* https://www.cgv-pro.fr/mentions-legales-explications (mentuibs légales)
* https://www.legalstart.fr/fiches-pratiques/relations-commerciales/mentions-legales-site-internet/#ancre1 (mentuibs légales)
* https://www.wonder.legal/fr/modele/cgu-cgv-site (conditions générales)
* https://www.fredericlejeune.be/lancer-un-site-web-e-commerce-cgu-cgv-mentions-legales-privacy-statement/ (conditions générales)
* https://www.captaincontrat.com/articles-gestion-entreprise/charte-donnees-personnelles-site (charte de données)
* https://www.ionos.fr/digitalguide/sites-internet/droit-dinternet/politique-de-confidentialite-sur-internet/ (politique confidentialité)
* https://fr.wikipedia.org/wiki/Politique_de_confidentialit%C3%A9 (politique confidentialité)
* https://mediaserver.cnam.fr/static/mediaserver/docs/cookies/PolitiquedeCookiesUbiCast.html (cookie)
* https://www.cookiepolicygenerator.com/cookies-policy-google-analytics/ (cookie)
