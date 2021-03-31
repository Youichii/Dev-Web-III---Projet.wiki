# 3.  Commandes en ligne
> En tant que client du restaurant, 
<br>je voudrais pouvoir passer commande en ligne 
> <br>afin de pouvoir lancer la préparation de ma commande.

<details>
<summary>Détails de la user story</summary>

<h3>1. Objectif et intérêt de la US</h3>

Un espace dans lequel le client peut visualiser l'ensemble de sa commande avant de la valider. Dans cette zone, il a encore la possibilité de modifier sa commande (supprimer un article, en augmenter la quantité). <br><br>

Le client pourra y vérifier la somme par article (quantité x prix) ainsi que le total de la commande.<br><br>

Un espace dans lequel le client va pouvoir configurer ses paramètres de commande. Le client devra choisir une heure de livraison et un moyen de réception de la commande (A domicile ou A enlever en magasin):<br><br>

Si il choisit de sélectionner la livraison à domicile, le client devra renseigner les paramètres suivants (les champs à remplir n'apparaissent que lorsque le bouton radio a été activé):<br>
- Adresse du client.
- Commentaire sur l'adresse (Indications supplémentaires si difficile à trouver).
- Moyen de payement (Liquide, Bancontact, Visa..).
Si il choisit de sélectionner la livraison à domicile, il n'aura pas de champs supplémentaires à renseigner.
Un espace commentaire est déployé pour accompagner la commande dans lequel il sera indiqué un quelconque commentaire alimentaire (Une allergie, un aliment que l'on aime pas...)<br>

Deux boutons seront finalement mis à la disposition du client :<br>
- Le premier est "Envoyer" c'est pour validation la commande. (retour à l'accueil avec un mail de confirmation de commande)
- Le second est "Annuler" c'est pour annuler la commande (retour à l'accueil sans mail de confirmation de commande)
> 
La mise en page :
- Mise en évidence du résumé de la commande et du prix.
- Cadre des commentaires accessibles.
- Indictions sur la commande regroupées.

<h3>2. Critères d'acceptation</h3>

En tant que client, je m'attends à ce que lorsque je clique sur le bouton "envoyer", je sois redirigé vers la page d'accueil et qu'il reçoive un mail de validation.<br><br>
En tant que client, je m'attends à ce que lorsque je sur le bouton "supprimer", je sois redirigé vers la page d'accueil sans recevoir de mail de validation.<br><br>
En tant que client, je m'attends à ce que lorsque je modifie les quantités de ses articles, le total s'adapte dans le recapitulatif de commande. <br><br>

<h3>3. Prérequis à la réalisation de cette US</h3>

Avant que cette page soit fonctionnelle, la gestion des comptes client doit être opérationnelle.<br><br>
Avant que cette page soit fonctionnelle, la barre de navigation doit être mise en place. <br><br>
Avant que cette page soit fonctionnelle, l'API rest doit être mise en place.<br><br>
Avant que cette page soit fonctionnelle, elle doit être connecté : <br>	
- Au serveur 
- A la base de données
- A la page du Menu 
Pour que le client puisse acceder à cette page : Il doit être connecté à son compte.<br> 
<h3>4. Emplacement de la fonctionnalité</h3>

Cette page est disponible depuis la page menu (accessible dans la bannière de validation lorsque l'on clique sur Menu) lorsque l'on clique sur le bouton valider commande.<br><br>
Cette page est disponible depuis l'URL. <br>

<h3>5. Maquettes</h3>

<details>
<summary>voir plus</summary>

![](https://github.com/Youichii/Dev-Web-III---Projet/blob/main/informations%20projet/images/Maquette_Panier_us3.png)

</details>



<h3>6. Développement des différents champs présents</h3>

- Un incrémenteur pour les quantités d'articles (dans le tableau de commande). 
- Un menu déroulant pour selectionner l'heure à laquelle la commande doit être prête. (Required)  
- Deux boutons radio (A domicile ou A enlever en magasin) pour selectionner le type de livraison. (Required)
- Si le bouton A domicile à été selectionner => Apparitions de 2 champs textes : 
	- Adresse de livraison (Contient par défault l'adresse du client enregistré dans son compte) (Required - 50 caracteres) 
	- Commentaire sur l'adresse (Facultatif - 100 caractères)
                                             => Apparition de 3 boutons radios : 
	- Les 3 moyens de payements ( Liquide, Bankcontact, Visa) (Required)
- Un champ text de commentaire sur la commande (Facultatif - 200 caracteres) 
- Deux boutons (Annuler et Commander) 

<h3>7. API</h3>

Fonction Récupérer les valeurs de la table Intermédiaire (Get) (end-point:/orders/{user-ID})<br><br>
Fonction Modifier les quantités dans la table Intermédiaire (Put) (endpoint:/orders/quantity)<br><br>
Fonction Envoyer l'entièreté des informations ( Informations client et Information commande) dans la Table des commandes lorsque l'on clique sur le bouton Commander. (Post) (endpoint: /orders) <br><br>
Fonction Supprimer la ligne de la table Intermédiaire lorsque l'on clique sur le bouton Commander et le bouton Annuler. (Delete) (endpoint : /orders)<br><br>

<h3>8. Librairies nécessaires / particularités techniques</h3>

Il n'y a pas de librairies à utiliser pour cette page. 

<h3>9. En cas de réussite</h3>

Frontend : <br>
En cas de validation, le client sera redirigé vers la page d'accueil du restaurent et recevra un mail de confirmation de sa commande. <br>
En cas d'annulation, le client sera redirigé vers la page d'accueil du restaurent mais ne recevra pas de mail de confirmation. <br>
Si le client n'effectue aucune action et quitte la page, la commade reste enregistré dans une table intermédiaire ce qui fait qu'il retrouvera sa commande intact en revenant sur la page. <br><br>
Backend : <br>
Lors de la validation de la commande, les données vont s'enregistrer dans la base de donnée (table des commandes) et le serveur de mail génère un mail automatique reprenant le résumé de la commande. 
(même or validation)

<h3>10. En cas d'erreur</h3>

Un message est généré sur la page du client lui indiquant la nature du problème : <br>
- Le problème vient de lui : Il n'a pas renseigné tous les champs ? Il a entré une adresse non valide ?
- Le problème vient de chez nous : On lui dit que le problème ne vient pas de lui et que nous mettons tout en compte pour régler le problème au plus vite ( Envoyer un mail lorsque le site est de nouveau accessible ? )

</details>



# 9. Modification des informations
> En tant que patron du restaurant, 
<br>, je souhaite pouvoir modifier des informations telles que les menus, les horaires, le numéro de téléphone, l'adresse mail, le rayon de livraison et les photos de la page d'accueil sur le site 
> <br>afin qu’il reste d’actualité.

<details>
<summary>Détails de la user story</summary>

<h3>1. Objectif et intérêt de la US</h3>

Le patron change souvent ses menus ainsi que les photos et les heures d'ouverture. Il souhaite le faire de manière facile et sans devoir à chaque fois faire appel à nous pour lui apporter les modifications. De plus notre client ne s'y connait pas en informatique et en programmation, c'est pourquoi il souhaite pouvoir le faire directement via le site.

<h3>2. Critères d'acceptation</h3>

En tant qu'administrateur, 
<br>je m'attends à ce que lorsque je vais sur la page "Modifications", 
<br>je puisse avoir accès aux champs de modifications des photos, menus, horaires, contacts et rayon de livraison.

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

![maquette](https://github.com/Youichii/Dev-Web-III---Projet/blob/main/informations%20projet/images/Capture_d%E2%80%99%C3%A9cran_2021-02-24_%C3%A0_10.28.05.png)

</details>

<h3>6. Développement des différents champs présents</h3>

<br>- Deux champs text (matin et soirée) pour chaque jour de la semaine. Les champs seront remplis par défaut avec les heures actuelles.
<br>- Un champ text pour le titre de chaque plat
<br>- Un champs text pour le descriptif de chaque plat
<br>- Un champs text pour le prix de chaque plat
<br>- idem pour les boissons
<br>- Un champs text pour l'adresse mail
<br>- Un champs text (avec un format spécifique pour les numéros) pour le numéro de téléphone,
<br>- Un champs text pour le rayon de livraison
<br>- Un bouton pour importer des photos depuis l'ordinateur.
<br> Un bouton "Supprimer" à côté de chaque photo déjà existante,
<br>- Un bouton "Supprimer" à côté de chaque plat déjà existant,
<br>- Un bouton "Modifier" de type onsubmit pour enregistrer les horaires,
<br>- Un bouton "Modifier" de type onsubmit pour enregistrer les menus,
<br>- Un bouton "Modifier" de type onsubmit pour enregistrer les photos.
<br>- Un bouton "Modifier" de type insubmit pour enregistrer le numéro de téléphone et l'adresse mail,
<br>- Un bouton "Modifier" de type insubmit pour enregistrer rayon de livraison.

Lorsqu'on clique sur un bouton "Modifier" ou "Supprimer", les modifications seront directement envoyées à la base de données. Cette dernière remplacera les anciennes informations par les nouvelles.

<h3>7. API</h3>

Horaire: 
- GET afin de récupérer les horaires de la table avec l'URL /timetable
- PUT afin de modifier les horaires de la table avec l'URL /new-timetable.

Menus:
- GET afin de récupérer les menus de la table avec l'URL /menu/{id}
- PUT afin de modifier les menus dans la table avec l'URL /new-menu/id/{id}/name/{name}/price/{price}/desc/{desc}
- DELETE afin de supprimer un plat de la table avec l'URL /old-menu/id/{}

Photos:
- GET afin de récupérer les photos de la table /pictures
- PUT afin de modifier les photos de la table avec l'URL /new-picture/id/{id}
- DELETE afin de supprimer des photos de la table avec l'url /old-picture/id/{id}

Contacts:
- GET afin de récupérer le numéro de téléphone et l'adresse mail de la table avec l'URL /contact/tel/{tel}/mail/{mail}
- PUT afin de les modifier de la table avec l'URL /new-contact/new_tel/{new_tel}/new_mail/{new_mail}

Rayon de livraison:
- GET pour récupérer le rayon de livraison de la table avec l'URL /distance
- PUT afin de la modifier de la table avec l'URL avec l'URL /new-distance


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



# 11. Compteur visiteurs
> En tant que patron du restaurant, 
<br>je souhaite avoir un compteur de visiteurs
> <br>afin de surveiller l’activité de mon site et de pouvoir adapter au mieux mes services.

<details>
<summary>Détails de la user story</summary>

<h3>1. Objectif et intérêt de la US</h3>

La US consiste donc en  l'implémentation d'un compteur de visiteur.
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
Le compteur de visiteur est implémenté dans le code html de la page d'accueil. Le graphe ne prend pas toute la page, il occupe la plage en haut à gauche. <br>
Il est nécessaire d'avoir les permissions requises pour accéder à cette url (/statistiques). Dans le cas où une personne ne possédant pas les permissions adéquates tente d'y accéder, un message d'erreur lui est renvoyé. <br>
Les permissions nécessaires sont identifiées par un username et password spécifiques.

<h3>5. Maquettes</h3>

<details>
<summary>voir plus</summary>

![](https://github.com/Youichii/Dev-Web-III---Projet/blob/main/informations%20projet/images/Stat.jpg)

</details>

<h3>6. Développement des différents champs présents</h3>

Nous pouvons retrouver la barre de navigation, qui est un composant à réutiliser.
Afficher un graphe qui reprend l'activité du site (possibilité par heure, par jour, par semaine, par mois et par an).<br>
Les données affichées proviennent de Google Analitics. Les autres champs que l'on pourra retrouver proviennent de Google Analitics.<br>
Et pour finir, nous retrouvons le pied de page, qui est également un composant React à réutiliser.

<h3>7. API</h3>

/

<h3>8. Librairies nécessaires / particularités techniques</h3>

Il faut travailler avec Google Analitics et l'implémenter dans le code (se fait via un code à placer dans le html).

<h3>9. En cas de réussite</h3>

En cas de réussite, les statistiques affichent le nombre de personnes présentes sur le site (possibilité par heure, par jour, par semaine, par mois et par an), dans le cas où c'est l'administrateur qui accède à la page.<br>
Par défaut, c'est par heure que cela s'affiche.<br>
<br>
Si un client tente d'accéder à l'URL de cette page, il ne verra pas le contenu de cette page mais aura un message d'erreur indiquant qu'il n'a pas les permissions.

<h3>10. En cas d'erreur</h3>

En cas d'erreur, un message d'erreur s'affiche au lieu du graphe.

</details>



# 14. Communauté
> En tant que patron du restaurant,<br>
> Je souhaite pouvoir retrouver tous les comptes clients<br>
> Afin de pouvoir gérer la communauté.

<details>
<summary>Détails de la user story</summary>

<h3>1. Objectif et intérêt de la US</h3>

Cette User Story sera définie par une page web uniquement accessible par le patron du restaurant après s’être connecté avec ses identifiants personnels. Un onglet “Communauté” lui sera alors accessible dans le menu de navigation du site web. 
Une fois sur cette page, le patron pourra voir l’ensemble de ses clients inscrits sur son site. Il pourra en voir 9 par page et disposera de flèches sur les côtés afin d’afficher d’autre clients. Pour faciliter sa recherche, il y aura la possibilité de filtrer plus précisément pour trouver un client spécifique (ou un groupe de client) selon sa localité, son nom/prénom et selon sa popularité auprès du restaurant (blacklisté ou non). 

Le patron sera également capable d’ajouter un commentaire sur le client de son choix (par exemple pour signaler une remarque ou autre) et/ou s'il le souhaite, marqué un client comme “blacklisté”. 

L’objectif de cette page est donc d’avoir une vue d’ensemble des clients de son restaurant et de noter au fur à mesure si des clients commettent des infractions (fausse commande, spam, …) envers son établissement (ou au contraire, placer une note positive). 

Il est également à noter que lorsqu’un client sera blacklisté, il pourra toujours accéder à son compte mais sera incapable de passer commande et verra un message sur son profil personnel de la raison pour laquelle il n’est plus capable de passer commande. 

<h3>2. Critères d'acceptation</h3>

> En tant que patron, <br>
> Je m’attends à avoir accès à “communauté”<br>
> lorsque je me connecte avec des identifiants avec des accès d’administrateur 

> En tant que patron,<br>
> Je m’attends à être correctement redirigé vers la page de mes clients<br>
> Lorsque je clic sur le bouton “communauté” de la navigation 

> En tant que patron,<br>
> Je m’attends à voir tous mes clients avec leurs informations à jours<br>
> Lorsque je suis sur la page de la communauté 

> En tant que patron,
> Je m’attends à ce que les clients que je désire blacklister et leur(s) commentaire(s) personnel s’affichent correctement en fonction de ce que j’ai choisi<br>
> Lorsque j’appuie sur le bouton “enregistrer” du client choisi 

> En tant que patron,<br> 
> Je m’attends à ce que les clients que j’ai blacklisté ne peuvent plus passer commande<br> 
> lorsqu’ils se connectent sur le compte 

> En tant que patron,<br> 
> Je m’attends à ce que le client soit averti par mail<br> 
> Lorsqu’il se fait blacklister 

> En tant que patron,<br> 
> Je m’attends à ce que les clients défilent correctement<br>
> Lorsque je clic sur les flèches de navigation de la page 

> En tant que patron,<br>
> Je m’attends à ce que les bons clients s’affichent<br>
> Lorsque j’effectue une recherche d’un client (ou groupe de clients) dans la barre de recherche 

<h3>3. Prérequis à la réalisation de cette US</h3>

Afin que cette US puisse être menée à bien, il faut au préalable avoir réalisé : 

* Le système d’inscription/connexion (US7) 

* Un accès admin spécifique pour le parton lorsqu'il rentre un identifiant et mdp correspondant (TT + US9) 

* Un serveur de contact afin qu’un mail puisse s’envoyer aux clients blacklistés (TT) 

* La base de données avec les tables spécifiques et les informations à jour des clients (TT) 

* La barre de navigation et le pied de page en tant que “components” React (TT)

<h3>4. Emplacement de la fonctionnalité</h3>

On pourra accéder à cette fonctionnalité de 2 manières. La seule condition est qu’il faut être connecté avec des identifiants correspondant à ceux du patron. 
 
Un bouton “Communauté” sera implémenté dans la barre de navigation et qui sera donc accessible quelle que soit la page où se trouve la patron (car la barre de navigation reste la même, seul l’onglet ou l’on se trouve sera souligné dans la barre de navigation pour plus de clarté). Ce sera donc dans les “components” de React, celui de la barre de navigation plus précisément, que ce bouton sera implémenté. 

Le patron peut également y accéder directement avec l’url de la page (qui devrait ressembler à www.chickandfish.be/communauté) à condition qu’il soit connecté. 

La US sera codée dans /client/public/communaute.html et /client/src/communaute.js/css 

<h3>5. Maquettes</h3>

<details>
<summary>voir plus</summary>

![maquette_logo](https://github.com/Youichii/Dev-Web-III---Projet/blob/main/informations%20projet/images/maquette_commu.png)

</details>

<h3>6. Développement des différents champs présents</h3>

* La barre de navigation est un composant à réutiliser (avec React) 

* Les informations des clients sont des données à importer de la base de données 

* La section “commentaire” disponible pour chaque client, est un champ de type “string” que le patron pourra choisir de remplir comme bon lui semble (une limite de 500 caractères peut être imposée) 

* Chaque client sera composé d’un formulaire (balise form) de 2 valeurs. Une pour le commentaire et une pour le “Blacklist” 

* Le bouton à coté de “Blacklister ?”sera de type radio et sera coché pour un “TRUE” et non coché pour un “FALSE” 

* “Sauvegarder” est un bouton qui enverra tous les champs du formulaire pour les mettre à jour dans la base de données (donc uniquement commentaire et blacklister) 

* La barre de recherche est composée de : 

    > Nom : string qui recherche les personnes au nom correspondant 

    > Prénom : string qui recherche les personnes au nom correspondant 

    > Localité : integer qui recherche les personnes de cette localité 

    > Numéro : string qui recherche les personnes avec ce numéro de gsm/téléphone 

    > Blacklisté : input de type radio avec deux options (OUI ou NON) qui filtre les personnes blacklistées ou non 

    > Recherche : input de type bouton qui va appliquer les filtres ci-dessus et retourner la recherche correspondante 

  Ce système de filtre permet la recherche d’une ou plusieurs personne(s), les filtres peuvent se cumuler pour affiner la recherche. 

* Le pied de page (footer) est également un composant React à implémenter. 

<h3>7. API</h3>

Il y aura 3 API ; 

* La première sera lors d’un clic sur l’onglet “communauté”. Il enverra une requête GET sur api/communaute/ afin d’afficher dynamiquement tous les clients enregistrés dans la BD et également afficher le code statique de la page HTML.  

* La suivante sera lors d’une recherche de clients spécifiques, lors d’un clic sur le bouton “rechercher”, une requête GET s’enverra sur api/communaute/filter avec les paramètres choisis dans la barre de recherche et effectuera une requête SQL sur la base de données (SELECT …) en fonction de ces paramètres et renverra la table avec les clients voulus 

* Enfin la dernière API sera lors de l’ajout/modification d’un commentaire sur un client et de la modification de son statut (blacklisté), lorsque le patron clic sur le bouton “enregistrer en dessous d’un profil client. Cette requête enverra un POST sur api/communaute/update et le server-side enverra un requête SQL (UPDATE TABLE …) avec les nouveautés apportées au client spécifique. 

<h3>8. Librairies nécessaires / particularités techniques</h3>

Aucune librairie externe ne doit être utilisée pour réaliser cette fonctionnalité. Il faut juste utiliser du CSS/HMTL pour la forme, du JS/AJAX pour les connectivités avec la DB, utiliser node.js (+ son framework express.js) pour le backend et React pour le frontend. 

<h3>9. En cas de réussite</h3>

En cas de réussite (chargement de page ou modification de client), le patron sera dirigé sur la page communauté, avec les informations de ses clients mises à jour. 

Lors de l’application d’un filtre, la page chargera automatiquement les clients filtrés, sans rafraichir la page. 

<h3>10. En cas d'erreur</h3>

Si un client ou tout autre personne non-autorisée tente d’accéder à cette page via l’url (www.chickandfish.be/communauté Par exemple), il ne doit pas pouvoir voir le contenu de cette page. Il doit soit être redirigé vers la page de connexion/inscription soit obtenir un message d’erreur sur la page communauté tel que “Personne non-autorisée, vous devez vous connectez en tant qu’administrateur pour avoir accès à cette page.”  

Le champs “commentaire” de chaque client, doit contenir l’attribut nécessaire (maxlength=”value” en HTML) pour limiter le nombre de caractères que le patron peut entrer afin que ce nombre correspondent à celui de la case prévue à cet effet dans la base de données afin d’éviter toute erreur d’encodage. De plus, tout le commentaire sera converti en string afin que le type du commentaire soit toujours en string, pour que la base de données reçoive également le bon type (si le patron encode un 18, le résultat est : “18”) 

Si la recherche de personnes spécifiques avec la barre de recherche n’aboutit à aucune personne, un message doit s’afficher précisant que, par exemple, “cette recherche ne correspond à aucune personne”. 

</details>


<h6>L'ensemble des user stories peuvent être retrouvées [[ici|https://github.com/Youichii/Dev-Web-III---Projet/wiki/User-stories]].</h6>