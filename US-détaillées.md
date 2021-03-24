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



# 9. blbl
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