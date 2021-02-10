<html>

# 1. Carte du restaurant
> En tant que client du restaurant, 
<br>je voudrais pouvoir avoir accès à l’onglet “carte du restaurant” 
> <br>afin de savoir ce que propose le restaurant.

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


# 2. Panier de commandes
> En tant que client du restaurant, 
<br>je voudrais pouvoir avoir accès à l’onglet “panier” 
> <br>afin de pouvoir passer commande en ligne.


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
> <br>je reçoive un mail de confirmation. 

> * En tant que client du restaurant,
<br> je m’attends à ce que lorsque j’ai validé ou annulé ma commande, 
><br>je sois redirigé vers la page d'accueil.


</details>


# 3. Organisation commandes
> En tant que staff du restaurant, 
<br>je souhaite récolter certaines informations des commandes sur une page dédiée 
> <br>afin d’en faciliter l’organisation.

<details>
  <summary>Détails de la user story</summary>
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
<br>je voudrais recevoir un mail 
> <br>afin de savoir l’état de ma commande.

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
<br>je voudrais pouvoir avoir accès à l’onglet “informations” 
> <br>afin d’avoir des informations sur le restaurant.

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
> <br>afin de pouvoir passer des commandes.


# 7. Accueil
> En tant que client du restaurant, 
<br>je voudrais pouvoir avoir accès à l’onglet “accueil” 
> <br>afin d’avoir une idée principale du restaurant.


# 8. Modification des informations
> En tant que patron du restaurant, 
<br>je souhaite pouvoir modifier des informations sur le site 
> <br>afin qu’il reste d’actualité.
 

# 9. Statistiques
> En tant que patron du restaurant, 
<br>je voudrais collecter sur une page précise des statistiques à propos de mes clients 
> <br>afin d’adapter au mieux mes services.


# 10. Compteur visiteurs
> En tant que patron du restaurant, 
<br>je souhaite avoir un compteur de visiteurs sur la même page que les statistiques 
> <br>afin de surveiller l’activité de mon site.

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
<br>je souhaite avoir une page reprenant l’historique de toutes les commandes 
> <br>afin de garder des traces.
 

# 13. Page comptes clients
> En tant que patron du restaurateur, 
<br>je souhaite avoir une page reprenant tous les comptes clients 
> <br>afin de pouvoir gérer la communauté.

</html>