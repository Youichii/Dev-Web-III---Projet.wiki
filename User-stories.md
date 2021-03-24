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
<br> je m’attends à ce que quand j’ouvre le menu, 
><br>les informations soient à jour.</p>

</details>


# 2. Prévisualisation de commande
> En tant que client du restaurant, 
<br>je souhaite que lorsque je fais ma sélection depuis le menu, j'ai un aperçu de mon panier
> <br>afin de pouvoir contrôler le coût total et la quantité.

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
<br> je m’attends à ce que lorsque j'ajoute un article à mon panier, 
><br>le panier s'actualise. </p>

</details>


# 3. Commandes en ligne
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
><br>je sois redirigé vers la page d'accueil.</p>

</details>

<h6>La description complète et détaillée de la US 3 peut être retrouvée [[ici|https://github.com/Youichii/Dev-Web-III---Projet/wiki/US-d%C3%A9taill%C3%A9es#3--commandes-en-ligne]].</h6>


# 4. Organisation commandes
> En tant que staff du restaurant, 
<br>je souhaite récolter les informations telles que les coordonnées clients et le récapitulatif de la commande 
> <br>afin de faciliter la préparation et livraison des commandes.

<details>
  <summary>Détails de la user story</summary>

<p><h3>Description : </h3> 

* La page est composée de containers où passent successivement les commandes selon leurs état d’avancement : 
 	1. Container des commandes à faire (commande passée)
 	2. Container des commandes en préparation (commande en cuisine) 
 	3. Container des commandes en livraison (commande à livrer) </p>

* Une commande passe d’une étape à l’autre via un bouton.
* Après avoir été livré une commande part directement dans l'historique des commandes.
* Chaque commande est toujours accompagné des informations nécessaires à la livraison à savoir :
- Nom
- Commande
- Heure
- Adresse
- Contact
* Pour ces deux pages, le pied de page contient mention légale + facebook + instagram, et la bannière contient un menu pour aller à l’accueil, aux informations, à la carte, au panier, et au sign in / sign up.

<p><h3>Critères d’acceptation : </h3> 

> * En tant que staff, 
<br>je m'attends à ce que les commandes passées par les clients arrivent directement dans le container à faire.

> * En tant que staff, 
<br>je m’attends à ce que lorsque je j’appuie sur un bouton ‘done’, 
><br>les commandes passent du container ‘à faire’ à ‘en préparation’ et de ‘en préparation’ à ‘en livraison’.

> * En tant que staff, 
<br>je m’attends à ce que quand j’appuie sur le bouton ‘done’, 
><br>les commandes passent du container ‘en préparation’ à l’historique.</p>

</details>


# 5. Mail état commande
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
><br>je reçoive un mail me l'indiquant. </p>

</details>


# 6. Informations du restaurant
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
><br>j’obtienne les informations tel que le numéro de téléphone, l’itinéraire, les horaires d’ouvertures, ainsi que le rayon de livraison. </p>

</details>


# 7. Compte personnel 
> En tant que client du restaurant, 
<br>je souhaite avoir un compte personnel 
> <br>afin de garder mes données en mémoire.

<details>
  <summary>Détails de la user story</summary>
<p><h3>Description : </h3> 

* Page contenant un formulaire pour l’inscription avec les infos suivantes :
   * nom (require)
   * prénom (require)
   * adresse complète (commune en évidence) (require)
   * date de naissance (require)
   * numéro de téléphone (require)
   * adresse mail (require)
   * sexe (require)
   * mot de passe (require)
   * captcha (require)
   * cocher s’abonner à la newsletter
   * cocher politiques de confidentialité (require)

* Page pour la connexion avec les informations suivantes requises :
   * adresse mail comme username
   * mot de passe

* Page contenant le profil personnel du client :
   * Comporte toutes les informations entrées lors de l'inscription
   * Possibilité de modifier ;
      * Adresse complète
      * Numéro de téléphone
      * Adresse mail
      * Newsletter (case à cocher ou non)

* Pour ces trois pages, le pied de page contient mention légale + facebook + instagram, et la bannière contient un menu pour aller à l’accueil, aux informations, à la carte, au panier, et au sign in / sign up.</p>

<p><h3>Critères d’acceptation : </h3> 

> * En tant que client du restaurant,
<br> je m'attends à ce que lorsque je m'inscris sur le site,
> on me demande mon nom, prénom, adresse mail, date de naissance, numéro de telephone, adresse complète, sexe, mot de passe ainsi qu’une proposition d’inscription à la newslettre, une acceptation de la politique de confidentialité.

> * En tant que client du restaurant,
<br> je m’attend à ce que lorsque je m'inscris et que mon adresse mail est déjà utilisé,
> <br>on m’affiche un message d’erreur.

> * En tant que client du restaurant,
<br> je m’attend à ce que lorsque je me connecte au site avec un compte déjà existant,
> <br>on me renvoie vers la page d’acceuil.</p>

</details>


# 8. Accueil
> En tant que client du restaurant, 
<br>je voudrais savoir ce que le restaurant peut me proposer
> <br>afin de savoir si j'ai envie d'y passer commande.

<details>
  <summary>Détails de la user story</summary>
<p><h3>Description : </h3> 

Des clients enregistrés ou non enregistrés pourront accéder au site web qui sera présenté à première vue par une page d'accueil.
* Afficher des images du restaurant et des plats
* Afficher les avis des clients
* Créer un bouton Informations pour accéder à la page Informations
* Créer un bouton menu pour accéder à la page Menu
* Créer un bouton inscription pour accéder au formulaire d'inscription
* Créer un bouton connexion pour accéder au formulaire de connexion
* Créer un bouton panier pour accéder à la page du panier de commande
* Créer un lien vers les pages Facebook et Instagram du restaurant.</p>

<p><h3>Critères d’acceptation : </h3> 

> * En tant que client du restaurant,
<br> je m'attends à ce que lorsque je me dirige vers le site,
> une page d'accueil apparait avec une bannière et des images, et que je puisse naviguer sur le site.</p>

</details>

# 9. Modification des informations
> En tant que patron du restaurant, 
<br>je souhaite pouvoir modifier des informations telles que les menus et horaire sur le site 
> <br>afin qu’il reste d’actualité.

<details>
  <summary>Détails de la user story</summary>
<p><h3>Description : </h3> 

* Création d'une "Zone de texte" que le patron peut remplir comme il veut, qui servira de corps du mail.</p>

</details>

<h6>La description complète et détaillée de la US 9 peut être retrouvée [[ici|https://github.com/Youichii/Dev-Web-III---Projet/wiki/US-d%C3%A9taill%C3%A9es#9-modification-des-informations]].</h6>


# 10. Statistiques
> En tant que patron du restaurant, 
<br>je voudrais collecter des statistiques à propos de mes clients 
> <br>afin d’adapter au mieux mes services.

<details>
  <summary>Détails de la user story</summary>
<p><h3>Description : </h3> 

* Le patron du restaurant aura accès à une page lui montrant les statistiques de ses ventes. Ces statistiques seront répartis par tranche d'âge, sexe et commune.</p>

</details>


# 11. Compteur visiteurs
> En tant que patron du restaurant, 
<br>je voudrais collecter des statistiques à propos des visiteurs 
> <br>afin d’adapter au mieux mes services.

<details>
  <summary>Détails de la user story</summary>
<p><h3>Description : </h3> 

* Le patron pour voir un chiffre représentant le nombre de clients qui ont visité son site par mois.</p>

</details>

<h6>La description complète et détaillée de la US 11 peut être retrouvée [[ici|https://github.com/Youichii/Dev-Web-III---Projet/wiki/US-d%C3%A9taill%C3%A9es#11-compteur-visiteurs]].</h6>


# 12. Newsletters
> En tant que patron du restaurant, 
<br>je voudrais pouvoir envoyer des newsletters à mes clients 
> <br>afin de les informer des nouveautés. 
/// 
> En tant que client du restaurant, 
<br>je voudrais pouvoir recevoir des newsletters 
> <br>afin de rester informé des nouveautés.

<details>
  <summary>Détails de la user story</summary>
<p><h3>Description : </h3> 

* Chaque client ayant coché "Abonnement à la newsletters" recevront par mail les nouveautés lorsque le patron va en envoyer.</p>

</details>
 

# 13. Historique des commandes
> En tant que patron du restaurant, 
<br>je souhaite avoir un historique de toutes les commandes 
> <br>afin de garder des traces.

<details>
  <summary>Détails de la user story</summary>
<p><h3>Description : </h3> 

* Etant sur le profil utilisateur du patron, la barre de navigation se compose des boutons suivants:
   * Communauté
   * Historique
   * Statistiques
   * Modifications

* La page contiendra un bloc/mois reprenant l'ensemble des commandes passés en ligne au cours de ce mois.
Chacun de ces bloques sont eux-même repris dans le bloc de l'année en cours.</p>

<p><h3>Critères d’acceptation : </h3> 

> * En tant que patron du restaurant,
<br> je m'attends à ce que quand je sélectionne une année et un mois,
> je retrouve l'entièreté des commande que j'ai effectué.</p>

</details>


# 14. Page communauté comptes clients
> En tant que patron du restaurant, 
<br>je souhaite pouvoir retrouver tous les comptes clients 
> <br>afin de pouvoir gérer la communauté.

<details>
  <summary>Détails de la user story</summary>
<p><h3>Description : </h3> 

* Cette page reprend l'ensemble des profils clients du site. Elle permet au patron du restaurant de gérer sa communauté en bloquant certain clients pour différentes raisons (mauvais payeurs, personnes désagréables, ne vient pas chercher sa commande ect. Les personnes bloquées ne seront pas capables de se connecter à leurs comptes.</p>

<p><h3>Critères d’acceptation : </h3> 

> * En tant que patron du restaurant,
<br> je m'attends à ce que lorsqu'une personne bloqué tente de passer commande,
> elle soit informée par mail que le restaurant ne souhaite plus faire affaire avec elle lorsqu'elle se connecte. </p>

</details>
<h6>La description complète et détaillée de la US 14 peut être retrouvée [[ici|https://github.com/Youichii/Dev-Web-III---Projet/wiki/US-d%C3%A9taill%C3%A9es#14-communaut%C3%A9]].</h6>


</html>