<html>

# 1. Carte du restaurant
> En tant que client du restaurant, 
<br>je voudrais pouvoir voir le menu du restaurant
> <br>afin de savoir ce que je peux manger.

<details>
  <summary>Détails de la user story</summary>
<p><h3>Description : </h3> 

* La page contiendra un menu téléchargeable du restaurant au format pdf afin que le client puisse 
toujours avoir accès à la carte même en offline.
* Elle contiendra également 5 listes déroulantes pour chaque sections ;
 	1. Menu : qui regroupe tous les différents menus proposés
 	2. Poulet : tous les plats à base de poulet
 	3. Poisson : tous les plats à base de poisson
 	4. Boisson : toutes les boissons disponibles
 	5. Sauce : toutes les sauces disponibles
* Dans chaque liste déroulantes, chaque élément possèdera une icône cliquable pour que l’utilisateur 
puisse choisir les produits qu’il décide de commander.
* A la droite de la page, l’utilisateur pourra voir un petit récapitulatif de sa commande en cours 
avec juste le nombre d'articles et le prix.
* Le pied de page contient mention légale +  facebook + instagram, et la bannière contient un menu 
pour aller à l’accueil, aux informations, à la carte, au panier, et au sign in / sign up.
* Lorsque l’utilisateur est satisfait de sa commande, il pourra cliquer sur le bouton “aller au 
panier” pour finaliser sa commande.</p>

<p><h3>Critères d’acceptation : </h3> 

> * En tant que client du restaurant,
<br> je m’attends à ce que quand je sélectionne un produit,
><br>le compteur s’incrémente dans le menu ainsi que dans le panier. 

> * En tant que client du restaurant,
<br> je m’attends à ce que quand j’ouvre le menu, 
><br>les informations soient à jour.

> * En tant que client du restaurant,
<br> je m’attends à ce que tant que je n’ai pas Annulé ou Envoyé ma commande, 
><br>elle soit sauvegardée dans mon panier.

</details>


# 2. Commandes en ligne
> En tant que client du restaurant, 
<br>je voudrais pouvoir passer commande en ligne
> <br>afin de pouvoir lancer la préparation de ma commande.


<details>
  <summary>Détails de la user story</summary>
<p><h3>Description : </h3> 

* Page reprenant le panier de commandes du client. Cette page permet au client :
 	1. de voir les plats qu’il a commandé, 
 	2. d’en modifier la quantité, 
 	3. d’en supprimer, 
 	4. de choisir la date et l’heure de la commande,
 	5. de choisir s’il veut se faire livrer ou venir chercher sur place,
 	6. sélectionner l’adresse de livraison,
 	7. d’avoir une vue sur le total de la commande,
 	8. d’ajouter un commentaire ou une remarque si nécessaire 
 	9. de cliquer sur le bouton “Valider” pour finaliser la commande,
 	10. de cliquer sur “Annuler” s’il ne désire plus commander.
 	11. de choisir le moyen de paiement (liquide ou par carte)

* Le pied de page contient mention légale + facebook + instagram, et la bannière contient un menu 
pour aller à l’accueil, aux informations, à la carte, au panier, et au sign in / sign up.</p>

<p><h3>Critères d’acceptation : </h3> 

> * En tant que client du restaurant, 
<br> je m’attends à ce que lorsque je valide ma commande, 
><br>je reçoive un mail de confirmation. 

> * En tant que client du restaurant,
<br> je m’attends à ce que lorsque j’ai validé ou annulé ma commande, 
><br>je sois redirigé vers la page d'accueil.

</details>


# 3. Organisation commandes
> En tant que staff du restaurant, 
<br>je souhaite récolter les informations telles que les coordonnées clients et le récapitulatif de la commande 
> <br>afin de faciliter la préparation et livraison des commandes.

<details>
  <summary>Détails de la user story</summary>

## Attentes du Responsable : <br>

### **1) Critères d'acceptations** :<br>

En temps que responsable, je m'attends à ce que lorsque le client clique sur le bouton "envoyer", il soit redirigé vers la page d'accueil et qu'il reçoive un mail de validation. <br>
En temps que responsable, je m'attends à ce que lorsque le client clique sur le bouton "supprimer", il soit redirigé vers la page d'accueil sans recevoir de mail de validation.<br>
_//En temps que responsable, je m'attends à ce que lorsque le client modifie les //quantités de ses articles, le total s'adapte._
_// A mettre ?_ <br>

### **2) Explication textuelle** : <br>

- La page doit posséder : 

   - Un espace dans lequel le client peut visualiser l'ensemble de sa commande avant de la valider. Dans cette zone, il à encore la possibilité de 
     modifier sa commande (supprimer un article, en augmenter la quantité) via un bouton incrémenteur. <br>
   - Le client pourra y vérifier la somme par article (quantité x prix) ainsi que le total de la commande.<br>
   - Un espace dans lequel le client va pouvoir configurer ses paramètres de commande. Le client devra choisir une heure de livraison depuis un menu 
     déroulant et un moyen de réception de la commande (A domicile ou A enlever au magasin) Required via deux boutons radio :<br>

        - Si il choisit de sélectionner la livraison à domicile, le client devra renseigner les paramètres suivants (les champs à remplir n'apparaissent 
          que lorsque le bouton radio a été activé):<br>
                - Adresse du client _Required_ dans un champs texte.<br>
                - Commentaire sur l'adresse (Indications supplémentaires si difficile à trouver) _Facultatif_ dans un champs texte.<br>
                - Moyen de payement (Liquide, Ban contact, Visa..) _Required_<br>
        - Si il choisit de sélectionner la livraison à domicile, il n'aura pas de champs supplémentaires à renseigner.
   - Un espace commentaire est déployé pour accompagner la commande dans lequel il sera indiqué un quelconque commentaire alimentaire (Une allergie, un 
     aliment que l'on aime pas...)_Facultatif_<br>
   - Deux boutons seront finalement mis à la disposition du client :

       - Le premier est "Envoyer" c'est pour validation la commande. (retour à l'accueil avec un mail de confirmation de commande)<br>
       - Le second est "Annuler" c'est pour annuler la commande (retour à l'accueil sans mail de confirmation de commande)<br>
 
- La mise en page :

   - Mise en évidence du résumé de la commande et du prix.<br>
   - Cadre des commentaires accessibles.<br>
   - Indictions sur la commande regroupé.<br>

### **3) Prérequis** :

   - Avant que cette page soit fonctionnelle, elle doit être liée à la base de donnée ainsi qu'à la page du menu.<br>
   - Avant que cette page soit fonctionnelle, l'API reste doit être mise en place.<br>

### **4) Emplacement** : <br>
Cette page est disponible depuis la page menu (accessible dans la bannière de validation lorsque l'on clique sur Menu) lorsque l'on clique sur le bouton valider commande.

_5) L'API utilisé :_

_6) Les librairies :_

### **7) Validation** :

Frontend : En cas de validation, le client sera redirigé vers la page d'accueil du restaurent et reçoit un mail de confirmation de sa commande.<br>

Backend : Lors de la validation de la commande, les données vont s'enregistrer dans la base de donnée (table des commandes) et le serveur de mail génère un mail automatique reprenant le résumé de la commande.<br>

### **8) Echec** :

Un message est généré sur la page du client lui indiquant la nature du problème :

 - Le problème vient de lui : Il n'a pas renseigné tous les champs ? Il a entré une adresse non valide ?
 - Le problème vient de chez nous : On lui dit que le problème ne vient pas de lui et que nous mettons tout en compte pour régler le problème au plus 
   vite ( Envoyer un mail lorsque le site est de nouveau accessible ? )
<p><h3>Description : </h3> 

* La page est composée de containers où passent successivement les commandes selon leurs état 
d’avancement : 
 	1. Container des commandes à faire (commande passée)
 	2. Container des commandes en préparation (commande en cuisine) 
 	3. Container des commandes en livraison (commande à livrer) </p>

<p><h3>Critères d’acceptation : </h3> 

> * En tant que staff du restaurant, 
<br>je m'attends à ce que lorsque qu'une commande est passée par un client,
><br> elle arrive directement dans le container à faire.
 
> * En tant que staff du restaurant, 
<br>je m’attends à ce que lorsque je j’appuie sur un bouton ‘done’, 
><br>les commandes passent du container ‘à faire’ à ‘en préparation’ et de ‘en préparation’ à ‘en livraison’. 

> * En tant que staff du restaurant, 
<br> je m’attends à ce que quand j’appuie sur le bouton ‘done’, 
><br>les commandes passent du container ‘en préparation’ à l’historique.


</details>


# 4. Mail état commande
> En tant que client du restaurant, 
<br>je voudrais être averti de l'état d'avancement de ma commande 
> <br>afin de pouvoir m'organiser.

<details>
  <summary>Détails de la user story</summary>
<p><h3>Description : </h3> 

* Lorsque la commande a été passée, le client reçoit un mail de confirmation reprenant les 
informations générales de la commande (prix total + moyen de payement , heure de livraison, 
aliments choisis, adresse précisée) et un message précisant que la commande est en cours.
* Lorsque la commande est prête, le client reçoit un mail reprenant les informations générales de la 
commande (prix total + moyen de paiement, heure de livraison, aliments choisis, adresse précisée) 
et un message précisant que la commande est prête.

* Types de commande :
 	1. à livrer ; le mail est reçu lorsque le livreur démarre
 	2. à emporter ;  le mail est reçu lorsque le plat est prêt à être réceptionné.
	
* Le client reçoit également un mail lorsque la commande ne peut pas se faire pour x raisons, et qu’elle doit donc être annulée.</p>

<p><h3>Critères d’acceptation : </h3> 

> * En tant que client du restaurant, 
<br>je m’attends à ce que quand ma commande est prête à être retirée/livrée,
><br>je reçoive un mail me l'indiquant. 

</details>


# 5. Informations du restaurant
> En tant que client du restaurant, 
<br>je voudrais pouvoir avoir des informations telles que l'emplacement du restaurant et ses horaires ainsi qu'un contact
> <br>afin de pouvoir les joindre durant les heures d'ouverture

<details>
  <summary>Détails de la user story</summary>
<p><h3>Description : </h3> 

* Cette page reprend les informations suivantes :
        1. numéro de téléphone du restaurant
        2. adresse du restaurant + vue sur google maps
        3. heures d’ouverture
        4. une photo de la façade du restaurant

* Le pied de page contient mention légale +  facebook + instagram, et la bannière contient un menu 
pour aller à l’accueil, aux informations, à la carte, au panier, et au sign in / sign up.</p>

<p><h3>Critères d’acceptation : </h3> 

> * En tant que client du restaurant, 
<br> je m’attends à ce que lorsque je clique sur l’onglet ‘info’, 
><br>j’obtienne les informations tel que le numéro de téléphone, l’itinéraire, les horaires d’ouvertures, ainsi que le rayon de livraison. 
</details>


# 6. Compte personnel 
> En tant que client du restaurant, 
<br>je souhaite avoir un compte personnel 
> <br>afin de garder mes données en mémoire.


# 7. Accueil
> En tant que client du restaurant, 
<br>je voudrais savoir ce que le restaurant peut me proposer
> <br>afin de savoir si j'ai envie d'y passer commande.


# 8. Modification des informations
> En tant que patron du restaurant, 
<br>je souhaite pouvoir modifier des informations telles que les menus et horaire sur le site 
> <br>afin qu’il reste d’actualité.
 

# 9. Statistiques
> En tant que patron du restaurant, 
<br>je voudrais collecter des statistiques à propos de mes clients 
> <br>afin d’adapter au mieux mes services.


# 10. Compteur visiteurs
> En tant que patron du restaurant, 
<br>je voudrais collecter des statistiques à propos des visiteurs 
> <br>afin d’adapter au mieux mes services.

<details>
<summary>Détails de la user story</summary>

<h3>1. Critères d'acceptation</h3>

> En tant qu'administrateur, 
<br>je m'attends à ce que lorsque je vais sur la page des statistiques, 
> <br>je puisse voir des statistiques du nombre de personnes allant sur le site.


<h3>2. Objectif et intérêt de la US</h3>

La US permet à l'administrateur d'avoir un retour quant à l'activité de son site, afin de pouvoir s'améliorer pour essayer d'attirer plus de monde. <br>
C'est un outil très utile dans le cadre du marketing, afin de mesurer le retour sur investissement de différentes actions marketing. <br>
L'administrateur peut également vérifier que son site est un bon invertissement.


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


# 11. Newsletters
> En tant que patron du restaurant, 
<br>je voudrais pouvoir envoyer des newsletters à mes clients 
> <br>afin de les informer des nouveautés. 
/// 
> En tant que client du restaurant, 
<br>je voudrais pouvoir recevoir des newsletters 
> <br>afin de rester informé des nouveautés.
 

# 12. Historique des commandes
> En tant que patron du restaurant, 
<br>je souhaite avoir un historique de toutes les commandes 
> <br>afin de garder des traces.
 

# 13. Page comptes clients
> En tant que patron du restaurant, 
<br>je souhaite pouvoir retrouver tous les comptes clients 
> <br>afin de pouvoir gérer la communauté.

</html>