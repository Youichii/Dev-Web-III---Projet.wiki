# 3. Blbl
> En tant que patron du restaurant, 
<br>je voudrais collecter des statistiques à propos des visiteurs 
> <br>afin d’adapter au mieux mes services.

<details>
<summary>Détails de la user story</summary>

<h3>1. Objectif et intérêt de la US</h3>

La US permet à l'administrateur d'avoir un retour quant à l'activité de son site, afin de pouvoir s'améliorer pour essayer d'attirer plus de monde. <br>
C'est un outil très utile dans le cadre du marketing, afin de mesurer le retour sur investissement de différentes actions marketing. <br>
L'administrateur peut également vérifier que son site est un bon invertissement.

<h3>2. Critères d'acceptation</h3>

En tant qu'administrateur, 
<br>je m'attends à ce que lorsque je vais sur la page des statistiques, 
<br>je puisse voir des statistiques du nombre de personnes allant sur le site.

<h3>3. Prérequis à la réalisation de cette US</h3>

Pour réaliser cette requête, il est nécessaire de d'abord avoir un domaine joignable, afin que les gens puissent s'y rendre. <br>
L'implémentation de la page d'accueil est également nécessaire afin qu'ils aient une page sur laquelle atterir. <br>
De plus, il faut se renseigner à propos de Google Analitics, et puis l'implémenter.


<h3>4. Emplacement de la fonctionnalité</h3>

Les informations concernant cette US se trouvent sur une partie de la page reprenant différentes statistiques (/statistiques). <br>
Le compteur de visiteur est implémenté dans le code html de la page d'accueil.


<h3>5. Maquettes</h3>

<details>
<summary>voir plus</summary>

![](https://github.com/Youichii/Dev-Web-III---Projet/blob/main/src/img/Stat.jpg)

</details>


<h3>6. Développement des différents champs présents</h3>

Afficher un graphe qui reprend l'activité du site (possibilité par journée, par semaine, par mois et par an). <br>
Les données affichées sont proviennent de google analitics


<h3>7. API</h3>

Utilisation de google analitics (se fait via un code à placer dans le html)


<h3>8. Librairies nécessaires / particularités techniques</h3>

Il faut travailler avec Google Analitics et l'implémenter dans le code.


<h3>9. En cas de réussite</h3>

En cas de réussite, les statistiques affichent le nombre de personnes présente sur le site (possibilité par journée, par semaine, par mois et par an). <br>
Par défaut, c'est par journée que cela s'affiche. <br>
De plus, les données sont stockées dans la base de données.


<h3>10. En cas d'erreur</h3>

En cas d'erreur, un message d'erreur s'affiche au lieu du graphe.

</details>



# 9. Modification des informations
> En tant que patron du restaurant, 
<br>, je souhaite pouvoir modifier des informations telles que les menus et horaire sur le site 
> <br>afin qu’il reste d’actualité.

<details>
<summary>Détails de la user story</summary>

<h3>1. Objectif et intérêt de la US</h3>

Le patron change souvent ses menus ainsi que les photos et les heures d'ouverture. Il souhaite le faire de manière facile et sans devoir à chaque fois faire appel à nous pour lui apporter les modifications. De plus notre client ne s'y connait pas en informatique et en programmation, c'est pourquoi il souhaite pouvoir le faire directement via le site.

<h3>2. Critères d'acceptation</h3>

En tant qu'administrateur, 
<br>je m'attends à ce que lorsque je vais sur la page "Modifications", 
<br>je puisse avoir accès aux champs de modifications des photos, menus et horaires.


<h3>3. Prérequis à la réalisation de cette US</h3>

Avant de pouvoir permettre au patron de modifier quoi que ce soit il faudra lui créer un compte administrateur dont il sera le seul à l'utiliser. Ce compte, une fois connecté, lui ouvrira des pages et des sections dont lui seul peut voir.

Taches techniques
<br>-La base de données doit être fonctionnelle
<br>-La connexion au serveur
<br>-Lier la base de donnée au site
<br>-Architecture SQL
<br>-Création du compte admin avec mot de passe

US
<br>-Connexion

<h3>4. Emplacement de la fonctionnalité</h3>

L'accès à la page HTML "Modifications" sera visible sur la bannière uniquement après une connexion réussite avec le compte administrateur. Qu'on se trouve sur la page d'accueil ou autre, il suffit de cliquer sur "Modification" de la bannière et nous serons directement redirigé vers la page relative aux modifications.

<h3>5. Maquettes</h3>

<details>
<summary>voir plus</summary>
https://github.com/Youichii/Dev-Web-III---Projet/blob/main/EVERYTHING_BUT_REACT/DocumentsWiki/Capture_d’écran_2021-02-24_à_10.28.05.png


</details>


<h3>6. Développement des différents champs présents</h3>

<br>- Deux champs text (matin et soirée) pour chaque jour de la semaine. Les champs seront remplis par défaut avec les heures actuelles.
<br>- Un champ text pour le titre de chaque plat
<br>- Un champs text pour le descriptif de chaque plat
<br>- Un champs text pour le prix de chaque plat
<br>- idem pour les boissons
<br>- Un bouton pour importer des photos depuis l'ordinateur.
<br>- Un bouton "Modifier" de type onsubmit pour enregistrer les horaires,
<br>- Un bouton "Modifier" de type onsubmit pour enregistrer les menus,
<br>- Un bouton "Modifier" de type onsubmit pour enregistrer les photos.
Lorsqu'on clique sur un bouton "Modifier", les modifications seront directement envoyées à la base de données. Cette dernière remplacera les anciennes informations par les nouvelles.
 

<h3>7. API</h3>




<h3>8. Librairies nécessaires / particularités techniques</h3>

Nous n'utiliseront aucune librairie spécifique pour cette US.

<h3>9. En cas de réussite</h3>

Une fois connecté, le patron aura accès à une page HTML dédiée aux modifications qu'il souhaite apporter. Sur cette page il y aura:
-une section pour modifier les horaires,
-une section pour modifier les menus,
-une section pour modifier les photos.

Ces modification seront directement modifiées dans la base de données grâce a un API
Lorsque le patron aura cliquer sur les boutons "Modifier" un message d'alerte apparaîtra lui indiquant "Les modifications ont bien été enregistrés."
En rafraîchissant la page il devra voir les nouveautés qu'il a apportées. 

<h3>10. En cas d'erreur</h3>

Un message d'alerte apparaîtra lui indiquant "Erreur, les modifications n'ont pas pues être enregistrées." 

Aucune modification ne sera visible si on réactualise la page.


</details>



# 10. Compteur visiteurs
> En tant que patron du restaurant, 
<br>je voudrais collecter des statistiques à propos des visiteurs 
> <br>afin d’adapter au mieux mes services.

<details>
<summary>Détails de la user story</summary>

<h3>1. Objectif et intérêt de la US</h3>

La US permet à l'administrateur d'avoir un retour quant à l'activité de son site, afin de pouvoir s'améliorer pour essayer d'attirer plus de monde.<br>
C'est un outil très utile dans le cadre du marketing, afin de mesurer le retour sur investissement de différentes actions marketing.<br>
L'administrateur peut également vérifier que son site est un bon invertissement.
Ces informations seront retransmises sous forme de graphe. Le graphe permet d'afficher les informations par heure, par jour, par semaine, par mois et par an.
Cette fonctionnalité n'est donc accessible que par l'administrateur, après s'être connecté avec ses identifiants personnels.

<h3>2. Critères d'acceptation</h3>

> En tant qu'administrateur, 
<br>je m'attends à ce que lorsque je vais sur la page des statistiques, 
> <br>je puisse voir des statistiques du nombre de personnes allant sur le site.

>En tant que client, 
<br>je m'attends à ce que lorsque je vais sur la page des statistiques,
>je puisse voir un message d'erreur indiquant que je n'ai pas les permissions pour accéder à cette page.

<h3>3. Prérequis à la réalisation de cette US</h3>

Pour réaliser cette requête, il est nécessaire de d'abord avoir un domaine joignable, afin que les gens puissent s'y rendre.<br>
L'implémentation de la page d'accueil est également nécessaire afin qu'ils aient une page sur laquelle atterir.<br>
De plus, il faut se renseigner à propos de Google Analitics, et puis l'implémenter.
Pour que l'administrateur puisse ensuite voir ces informations, il est nécessaire d'implémenter le système de connexion.(US7)<br>
Et ensuite de créer un mot de passe ainsi qu'un username spécifique au patron. (TT + US9)<br>
Et pour finir, la barre de navigation doit être créée afin de pouvoir se rendre sur la page statistiques.

<h3>4. Emplacement de la fonctionnalité</h3>

Les informations concernant cette US se trouvent sur une partie de la page reprenant différentes statistiques (/statistiques). Il est donc possible d'accéder à cette page soit via la barre de navigation, soit en tapant l'URL adéquate directement dans la barre de recherche.<br>
Le compteur de visiteur est implémenté dans le code html de la page d'accueil. Le graphe ne prend pas toute la page, il occupe la plage en haut à gauche.

<h3>5. Maquettes</h3>

<details>
<summary>voir plus</summary>

![](https://github.com/Youichii/Dev-Web-III---Projet/blob/main/src/img/Stat.jpg)

</details>

<h3>6. Développement des différents champs présents</h3>

Nous pouvons retrouver la barre de navigation, qui est un composant à réutiliser.
Afficher un graphe qui reprend l'activité du site (possibilité par heure, par jour, par semaine, par mois et par an).<br>
Les données affichées proviennent de Google Analitics. Les autres champs que l'on pourra retrouver proviennent de Google Analitics.<br>
Et pour finir, nous retrouvons le pied de page, qui est également un composant React à réutiliser.

<h3>7. API</h3>

/

<h3>8. Librairies nécessaires / particularités techniques</h3>

8. Librairies nécessaires / particularités techniques

Il faut travailler avec Google Analitics et l'implémenter dans le code (se fait via un code à placer dans le html).

<h3>9. En cas de réussite</h3>

En cas de réussite, les statistiques affichent le nombre de personnes présentes sur le site (possibilité par heure, par jour, par semaine, par mois et par an), dans le cas où c'est l'administrateur qui accède à la page.<br>
Par défaut, c'est par heure que cela s'affiche.<br>
<br>
Si un client tente d'accéder à l'URL de cette page, il ne verra pas le contenu de cette page mais aura un message d'erreur indiquant qu'il n'a pas les permissions.

<h3>10. En cas d'erreur</h3>

En cas d'erreur, un message d'erreur s'affiche au lieu du graphe.

</details>



# 14. Blbl
> En tant que patron du restaurant, 
<br>je voudrais collecter des statistiques à propos des visiteurs 
> <br>afin d’adapter au mieux mes services.

<details>
<summary>Détails de la user story</summary>

<h3>1. Objectif et intérêt de la US</h3>

La US permet à l'administrateur d'avoir un retour quant à l'activité de son site, afin de pouvoir s'améliorer pour essayer d'attirer plus de monde. <br>
C'est un outil très utile dans le cadre du marketing, afin de mesurer le retour sur investissement de différentes actions marketing. <br>
L'administrateur peut également vérifier que son site est un bon invertissement.

<h3>2. Critères d'acceptation</h3>

> En tant qu'administrateur, 
<br>je m'attends à ce que lorsque je vais sur la page des statistiques, 
> <br>je puisse voir des statistiques du nombre de personnes allant sur le site.

<h3>3. Prérequis à la réalisation de cette US</h3>

Pour réaliser cette requête, il est nécessaire de d'abord avoir un domaine joignable, afin que les gens puissent s'y rendre. <br>
L'implémentation de la page d'accueil est également nécessaire afin qu'ils aient une page sur laquelle atterir. <br>
De plus, il faut se renseigner à propos de Google Analitics, et puis l'implémenter.


<h3>4. Emplacement de la fonctionnalité</h3>

Les informations concernant cette US se trouvent sur une partie de la page reprenant différentes statistiques (/statistiques). <br>
Le compteur de visiteur est implémenté dans le code html de la page d'accueil.


<h3>5. Maquettes</h3>

<details>
<summary>voir plus</summary>

![](https://github.com/Youichii/Dev-Web-III---Projet/blob/main/src/img/Stat.jpg)

</details>


<h3>6. Développement des différents champs présents</h3>

Afficher un graphe qui reprend l'activité du site (possibilité par journée, par semaine, par mois et par an). <br>
Les données affichées sont proviennent de google analitics


<h3>7. API</h3>

Utilisation de google analitics (se fait via un code à placer dans le html)


<h3>8. Librairies nécessaires / particularités techniques</h3>

Il faut travailler avec Google Analitics et l'implémenter dans le code.


<h3>9. En cas de réussite</h3>

En cas de réussite, les statistiques affichent le nombre de personnes présente sur le site (possibilité par journée, par semaine, par mois et par an). <br>
Par défaut, c'est par journée que cela s'affiche. <br>
De plus, les données sont stockées dans la base de données.


<h3>10. En cas d'erreur</h3>

En cas d'erreur, un message d'erreur s'affiche au lieu du graphe.

</details>