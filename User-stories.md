<html>

# 1. Visibilité restaurant 
En tant que patron du restaurant, 
<br>je voudrais avoir un site web 
<br>afin d’augmenter la visibilité du restaurant.

<details>
  <summary>Détails de la user story</summary>
<p><label for="usr1"><h3>Description : </h3></label>
        <textarea name="usr1" id="usr1" name="test">
        Le client doit pouvoir accéder facilement au site web de “Chick ‘N’ Fish” lors d’une recherche sur le web. 
        Le site doit être agréable à regarder et facile à utiliser afin de permettre d’attirer et d’augmenter la 
        clientèle.</textarea></p>
<p><h3>Critères d’acceptation : </h3> 
        Lors d’une recherche web avec certains mot-clés (chick, fish, lln, restaurant,..), le site doit être facilement 
        accessible par le client.</p>
</details>


# 2. Commandes en ligne
En tant que patron du restaurant, 
<br>je voudrais avoir un site web 
<br>afin de permettre à mes clients de passer des commandes.

<details>
  <summary>Détails de la user story</summary>
<p><h3>Description : </h3> 
        Le client doit pouvoir passer des commandes en ligne.</p>
<p><h3>Critères d’acceptation : </h3> 
        Lorsque la commande a été émise, on peut alors retrouver ces informations dans la base de données. 
        La commande s’affichera également dans une page dédiée afin de pouvoir la gérer.</p>
</details>


# 3. Compte personnel 
En tant que client du restaurant, 
<br>je souhaite avoir un compte personnel 
<br>afin de pouvoir passer des commandes.

<details>
  <summary>Détails de la user story</summary>
<p><h3>Description : </h3> 
        Page contenant un formulaire pour l’inscription avec les infos suivantes :
                nom (require)
                prénom (require)
                adresse complète (commune en évidence) (require)
                date de naissance (require)
                numéro de téléphone (require)
                adresse mail (require)
                sexe (require)
                mot de passe (require)
                CAPTCHA (require)
                cocher s’abonner à la newsletter 
                cocher politiques de confidentialité (require)
        Page pour la connexion avec les informations suivantes requises :
                adresse mail comme username
                mot de passe

        Pour ces deux pages, le pied de page contient mention légale + facebook + instagram, et la bannière 
        contient un menu pour aller à l’accueil, aux informations, à la carte, au panier, et au sign in / sign up.</p>
<p><h3>Critères d’acceptation : </h3> 
        Lors de l’inscription de l’utilisateur, toutes les données s’enregistrent dans la base de données.
        Si l’adresse mail est déjà utilisée, l’utilisateur reçoit un message d’erreur précisant que l’adresse 
        mail est déjà attribuée.
        Lors de la connexion de l’utilisateur, celui-ci est renvoyé sur la page d’accueil, avec une bannière 
        l’accueillant durant quelques secondes. À condition que le mail et le mot de passe correspondent à une 
        entité de la base de données. Dans le cas contraire, un message d’erreur s’affiche.</p>
</details>

# 4. Carte du restaurant
En tant que client du restaurant, 
<br>je voudrais pouvoir avoir accès à l’onglet “carte du restaurant” 
<br>afin de savoir ce que propose le restaurant.

<details>
  <summary>Détails de la user story</summary>
<p><h3>Description : </h3> 
        -La page contiendra un menu téléchargeable du restaurant au format pdf afin que le client puisse 
        toujours avoir accès à la carte même en offline.
        -Elle contiendra également 5 listes déroulantes pour chaque sections ;
	-Menu : qui regroupe tous les différents menus proposés
        -Poulet : tous les plats à base de poulet
        -Poisson : tous les plats à base de poisson
        -Boisson : toutes les boissons disponibles
        -Sauce : toutes les sauces disponibles

        -Dans chaque liste déroulantes, chaque élément possèdera une icône cliquable pour que l’utilisateur 
        puisse choisir les produits qu’il décide de commander.
        -A la droite de la page, l’utilisateur pourra voir un petit récapitulatif de sa commande en cours 
        avec juste le nombre d'articles et le prix.
        -Le pied de page contient mention légale +  facebook + instagram, et la bannière contient un menu 
        pour aller à l’accueil, aux informations, à la carte, au panier, et au sign in / sign up.
        -Lorsque l’utilisateur est satisfait de sa commande, il pourra cliquer sur le bouton “aller au 
        panier” pour finaliser sa commande.</p>
<p><h3>Critères d’acceptation : </h3> 
        Chaque produit doit afficher ses caractéristiques réelles grâce à la base de données qui contient 
        les informations à jour de chaque produit.

        Lors d’un clic sur un item choisi, la quantité d’objet doit s’incrémenter correctement et le prix 
        doit s’y ajuster en fonction.

        Lorsque l’utilisateur veut finaliser sa commande et qu’il clique sur le bouton “aller au panier”, les 
        items sont envoyés dans la base de données et l’utilisateur est correctement redirigé vers la page “panier” 
        ou il retrouvera tous ses produits sélectionnés auparavant grâce aux données la DB.</p>
</details>

# 5. Panier de commandes
<br>En tant que client du restaurant, 
<br>je voudrais pouvoir avoir accès à l’onglet “panier” 
<br>afin de pouvoir passer commande en ligne.

<details>
  <summary>Détails de la user story</summary>
<p><h3>Description : </h3> 
        Page reprenant le panier de commandes du client. Cette page permet au client :
                - de voir les plats qu’il a commandé, 
                - d’en modifier la quantité, 
                - d’en supprimer, 
                - de choisir la date et l’heure de la commande,
                - de choisir s’il veut se faire livrer ou venir chercher sur place,
                - sélectionner l’adresse de livraison,
                - d’avoir une vue sur le total de la commande,
                - d’ajouter un commentaire ou une remarque si nécessaire 
                - de cliquer sur le bouton “Valider” pour finaliser la commande,
                - de cliquer sur “Annuler” s’il ne désire plus commander.
                - de choisir le moyen de paiement (liquide ou par carte)

        Le pied de page contient mention légale + facebook + instagram, et la bannière contient un menu 
        pour aller à l’accueil, aux informations, à la carte, au panier, et au sign in / sign up.</p>
<p><h3>Critères d’acceptation : </h3> 
       Une fois que le client valide sa commande, cette dernière est envoyée sur la page du staff afin 
        qu’il puisse la confirmer. Le client recevra un mail de confirmation de commande. Les données sont 
        envoyées dans la base de données, le client est ensuite renvoyé sur la page d’accueil.

	En appuyant sur le bouton “Annuler”, le client sera redirigé vers la page d’accueil.</p>
</details>

# 6. Organisation commandes
<br>En tant que staff du restaurant, 
<br>je souhaite récolter certaines informations des commandes sur une page dédiée 
<br>afin d’en faciliter l’organisation.

<details>
  <summary>Détails de la user story</summary>
<p><h3>Description : </h3> 
        La page est composée de containers où passent successivement les commandes selon leurs état 
        d’avancement : 
                Container des commandes à faire (commande passée)
                Container des commandes en préparation (commande en cuisine) 
                Container des commandes en livraison (commande à livrer) </p>
<p><h3>Critères d’acceptation : </h3> 
        Lorsqu'une commande arrive dans le container “A faire” après que la commande ait été passé, 
        puis via l’intervention du staff qu’elle passe dans les deux autres containers (En préparation  
        et en Livraison) et finalement qu’après la livraison, elle parte dans l’historique. 
        Toutes ces données sont placées dans le tableau adéquat dans la base de données selon leur état.</p>
</details>


# 7. Mail état commande
En tant que client du restaurant, 
<br>je voudrais recevoir un mail 
<br>afin de savoir l’état de ma commande.

<details>
  <summary>Détails de la user story</summary>
<p><h3>Description : </h3> 
        Lorsque la commande a été passée, le client reçoit un mail de confirmation reprenant les 
        informations générales de la commande (prix total + moyen de payement , heure de livraison, 
        aliments choisis, adresse précisée) et un message précisant que la commande est en cours.
        Lorsque la commande est prête, le client reçoit un mail reprenant les informations générales de la 
        commande (prix total + moyen de paiement, heure de livraison, aliments choisis, adresse précisée) 
        et un message précisant que la commande est prête.

        Types de commande :
                à livrer ; le mail est reçu lorsque le livreur démarre
                à emporter ;  le mail est reçu lorsque le plat est prêt à être réceptionné.
	
	Le client reçoit également un mail lorsque la commande ne peut pas se faire pour x raisons, et qu’elle doit donc être annulée.</p>
<p><h3>Critères d’acceptation : </h3> 
        Lorsque le mail a été envoyé à l’adresse adéquate.</p>
</details>



# 8. Informations du restaurant
En tant que client du restaurant, 
<br>je voudrais pouvoir avoir accès à l’onglet “informations” 
<br>afin d’avoir des informations sur le restaurant.

<details>
  <summary>Détails de la user story</summary>
<p><h3>Description : </h3> 
        Cette page reprend les informations suivantes :
                numéro de téléphone du restaurant
                adresse du restaurant + vue sur google maps
                heures d’ouverture
                une photo de la façade du restaurant

        Le pied de page contient mention légale +  facebook + instagram, et la bannière contient un menu 
        pour aller à l’accueil, aux informations, à la carte, au panier, et au sign in / sign up.</p>
<p><h3>Critères d’acceptation : </h3> 
        Lorsque ces données s’affichent correctement sur la page et qu’on peut également les retrouver dans 
        la base de données.</p>
</details>

# 9. Accueil
En tant que client du restaurant, 
<br>je voudrais pouvoir avoir accès à l’onglet “accueil” 
<br>afin d’avoir une idée principale du restaurant.

# 10. Modification des informations
En tant que patron du restaurant, 
<br>je souhaite pouvoir modifier des informations sur le site 
<br>afin qu’il reste d’actualité.
 
# 11. Statistiques
En tant que patron du restaurant, 
<br>je voudrais collecter sur une page précise des statistiques à propos de mes clients 
<br>afin d’adapter au mieux mes services.

# 12. Compteur visiteurs
En tant que patron du restaurant, 
<br>je souhaite avoir un compteur de visiteurs sur la même page que les statistiques 
<br>afin de surveiller l’activité de mon site.

# 13. Newsletters
En tant que patron du restaurant, 
<br>je voudrais pouvoir envoyer des newsletters à mes clients 
<br>afin de les informer des nouveautés. 
/// 
En tant que client du restaurant, 
<br>je voudrais pouvoir recevoir des newsletters 
<br>afin de rester informé des nouveautés.
 
# 14. Historique des commandes
En tant que patron du restaurant, 
<br>je souhaite avoir une page reprenant l’historique de toutes les commandes 
<br>afin de garder des traces.
 
# 15. Page comptes clients
En tant que patron du restaurateur, 
<br>je souhaite avoir une page reprenant tous les comptes clients 
<br>afin de pouvoir gérer la communauté.

</html>