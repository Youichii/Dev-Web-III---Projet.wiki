# API documentation

Pour documenter et détailler notre API au mieux, nous avons décidé d'utiliser la plateforme de collaboration pour le développement d'API [[Postman|https://www.postman.com/]].


**Postman** est d'abord connu comme une extension de navigateur pour la validation des API. Il est ensuite devenu l'outil de choix pour le développement, le test et la gestion des API pour les professionnels de l'assurance qualité. Postman peut fonctionner sur plusieurs systèmes d'exploitation, de Windows à Mac OS en passant par Linux. 
Postman possède plusieurs avantages ([[1|https://dzone.com/articles/postman-for-api-testing-pros-cons-and-alternative]]) ;

>_Convivialité_ <br>
Grâce à une interface simple, il est possible de créer rapidement de suites de tests en remplissant des modèles.
>

>_Accessibilité_ <br>
Il est également possible pour les utilisateurs de Postman d'accéder à leurs fichiers de manière transparente en se connectant à leur compte sur un appareil sur lequel est installée l'application Postman ou l'extension de navigateur Postman.
>

>_Fonctionnalités diverses_ <br>
Postman prend en charge toutes les méthodes HTTP possibles, la sauvegarde de la progression, la conversion des API en code, le changement de l'environnement de développement des API, et bien d'autres. 
>

>_Capacités de suivi des demandes_ <br>
Pour la réponse HTTP dans Postman, il prend en charge plusieurs codes d'état afin que les utilisateurs puissent vérifier la réponse. Il s'agit de Successful requests, Empty response, Bad request, et Unauthorized access, pour n'en citer que quelques-uns. 
>

<br>

***

<br>

Vous retrouverez ci-dessous un premier aperçu des différents endpoints présents dans l'API. <br>
Pour plus de détails et de documentation, vous pouvez aller sur cette [[page-ci|https://crimson-station-106120.postman.co/workspace/Team-ChickNFish~bec4cac2-887e-46c8-8c2d-c35500578eb6/documentation/15047648-888c1f35-f865-4015-8225-3ab1099ce472]] (il est nécessaire d'avoir été invité pour pouvoir voir la page). <br><br>


<table>
    <tr>
        <th>VERB</th>
        <th>URL</th>
        <th>Description</th>
        <th>PRE</th>
        <th>POST</th>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/orders/{IdCommande}</td>
        <td>Permet de récupérer les détails de la commande<br>d'un client en particulier.</td>
        <td>idCommande</td>
        <td> IdCommande <br> IdProduit <br> Quantite <br> Prix <br> Produit </td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/users/{IdClient}/address</td>
        <td>Permet de récupérer les informations concernant<br>l'adresse du client.</td>
        <td>IdClient</td>
        <td>Mail <br> Rue <br> Numero <br> Zip <br> Ville</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/orders</td>
        <td>Permet de récupérer les éléments d'une commande.</td>
        <td>/</td>
        <td>IdEtat, IdCommande <br> IdClient, Prenom <br> Gsm, HLivree <br> DateCommande, Commentaire <br> IdMethode, Rue <br> Numero, Zip <br> Ville, Prix</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/hours</td>
        <td>Permet de récupérer les heures de réception de<br>commande qui n'ont pas encore été choisie trop de fois.</td>
        <td>/</td>
        <td>HLivree</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/orders/users/{IdClient}</td>
        <td>Permet de récupérer l'identifiant de commande<br>d'un client.</td>
        <td>IdClient</td>
        <td>IdCommande</td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/api/orders/{IdCommande}/foods/{IdProduit}</td>
        <td>Permet de modifier la quantité d'un aliment lorsque le client passe commande.</td>
        <td>IdCommande <br> IdProduit <br> quantite</td>
        <td>OkPacket ([[*|https://dev.mysql.com/doc/internals/en/packet-OK_Packet.html]])</td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/api/orders/states</td>
        <td>Permet de modifier l'état d'une commande.</td>
        <td>IdEtat <br> idCom</td>
        <td>OkPacket ([[*|https://dev.mysql.com/doc/internals/en/packet-OK_Packet.html]])</td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/api/orders</td>
        <td>Permet de compléter les informations d'une<br>commande existante.</td>
        <td>IdCommande, IdMethode <br> Commentaire, HSelec <br> Rue, Numero <br> Zip, Ville</td>
        <td>OkPacket ([[*|https://dev.mysql.com/doc/internals/en/packet-OK_Packet.html]])</td>
    </tr>
    <tr>
        <td>DELETE</td>
        <td>/api/orders</td>
        <td>Permet de supprimer une commande.</td>
        <td>IdCommande</td>
        <td>OkPacket ([[*|https://dev.mysql.com/doc/internals/en/packet-OK_Packet.html]])</td>
    </tr>
    <tr>
        <td>POST</td>
        <td>/api/users</td>
        <td>Permet d'ajouter un utilisateur.</td>
        <td>Nom, Prenom <br> Anniversaire, Gsm <br> Mail, Genre <br> Mdp, Rue <br> Numero, Zip <br> Ville, Newsletter</td>
        <td>OkPacket ([[*|https://dev.mysql.com/doc/internals/en/packet-OK_Packet.html]])</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/connect-users/{mail}/{pwd}</td>
        <td>Crée un cookie si les informations de connexion sont correctes.</td>
        <td>Mail <br> Mdp</td>
        <td>IdClient <br> OU <br> {message : 'ko'}</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/connexion</td>
        <td>Vérifie si l'utilisateur est connecté.</td>
        <td>/</td>
        <td>{loggedIn:true, user:request.session.user} <br> OU <br> {loggedIn:false}</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/deconnexion</td>
        <td>Déconnecte l'utilisateur en supprimant la session</td>
        <td>/</td>
        <td>false</td>
    </tr>
    <tr>
        <td>POST</td>
        <td>/api/valider_commande</td>
        <td>Envoie un mail au client lorsqu'il envoie sa commande, afin de lui dire qu'elle a été validée.</td>
        <td>IdCommande, Prenom <br> HSelec, Mail </td>
        <td>{status:"success"}</td>
    </tr>
    <tr>
        <td>POST</td>
        <td>/api/commande_prete</td>
        <td>Envoie un mail au client lorsque sa commande est prête, et qu'il va bientôt la recevoir, ou peut venir la chercher.</td>
        <td>IdCommande, Prenom <br> IdMethode, Mail</td>
        <td>{status:"success"}</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/client/{IdClient}</td>
        <td>Permet de récupérer les informations pour le profil privé du client avec l'ID correspond à son cookie</td>
        <td>son idClient en paramètre</td>
        <td>Renvoi son pseudo, nom, prénom, rue, numéro, ville, zip, anniversaire, gsm, mail et genre</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/coord/horaires</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/coordoonees</td>
        <td>permet d'afficher toutes les coordonnées du restaurant</td>
        <td>/</td>
        <td>Renvoi le mail, la rue, le numéro, le zip, la ville et le gsm du restaurant</td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/api/client/mail</td>
        <td>en temps que client, permet de modifier son mail</td>
        <td>l'idClient du client connecté ainsi que son nouveau mail</td>
        <td>OkPacket</td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/api/client/phone</td>
        <td>en temps que client, permet de modifier son téléphone</td>
        <td>l'idClient du client connecté ainsi que son nouveau téléphone</td>
        <td>OkPacket</td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/api/client/adress</td>
        <td>en temps que client, permet de modifier son adresse</td>
        <td>l'idClient du client connecté anisni que sa nouvelle adresse</td>
        <td>OkPacket</td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/api/client/username</td>
        <td>en temps que client, permet de modifier son pseudo</td>
        <td>l'idClient du client connecté ainsi que son nouveau pseudo</td>
        <td>OkPacket</td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/api/coord/horaires</td>
        <td>en temps que patron, permet de modifier les horaires du restaurant</td>
        <td>l'idClient du patron qui est connecté ainsi que la(les) nouvelle(s) heures à modifier</td>
        <td>OkPacket</td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/api/coord/mail</td>
        <td>en temps que patron, permet de modifier le mail du restaurant</td>
        <td>l'idClient du patron qui est connecté ainsi que le nouveau mail du restaurant à modifier</td>
        <td>OkPacket</td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/api/coord/tel</td>
        <td>en temps que patron, permet de modifier le téléphone du restaurant</td>
        <td>l'idClient du patron qui est connecté ainsi que le nouveau téléphone du restaurant</td>
        <td>OkPacket</td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/api/coord/address</td>
        <td>en temps que patron, permet de modifier l'adresse du restaurant</td>
        <td>l'idClient du patron qui est connecté ainsi que la nouvelle adresse du restaurant</td>
        <td>OkPacket</td>
    </tr>
    <tr>
        <td>POST</td>
        <td>/api/menu</td>
        <td>En temps que patron, permet de rejouter un élément au menu</td>
        <td>l'idClient du patron qui est connecté ainsi que le catégorie, le nom, le prix et la description du nouvel élément à rajouter au menu</td>
        <td>OkPacket</td>
    </tr>
    <tr>
        <td>DELETE</td>
        <td>/api/menu</td>
        <td>En temps que patron, permet de supprimer un élément du menu</td>
        <td>l'idClient du patron qui est connecté ainsi que l'idProduit de l'élément à supprimer</td>
        <td>OkPacket</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
       <tr>
        <td>GET</td>
        <td>/api/users</td>
        <td>Récupère toutes les informations des clients inscrit sur le site pour remplir la page communauté. </td>
        <td>/</td>
        <td>Nom <br> Prenom <br> Ville <br> GSM <br> Mail <br> Status <br></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/comment</td>
        <td>Récupère tous les commentaire fait sur tous les clients par le patron.</td>
        <td>/</td>
        <td>Commentaire</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/menu</td>
        <td>Récupère l'ensemble du contenu de la table Menu pour remplir la page Menu.</td>
        <td>/</td>
        <td>IdProduit <br> Produit <br> Description <br> Prix </td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/historical</td>
        <td>Récupère l'ensemble du contenu de la table Historique pour remplir la page Historique. </td>
        <td>/</td>
        <td>IdHistComm <br> IdClient <br> DateCommande <br> Ville <br> Produit <br> Total </td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/usernom/{Nom}</td>
        <td>Récupère les informations dans la table client, où le Nom vaut {Nom}.</td>
        <td>Nom</td>
        <td>Nom <br> Prenom <br> Ville <br> GSM <br> Mail <br> Status </td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/categories</td>
        <td>Récupère les catégories de la page catégorie afin de remplir les fieldset de la page Menu. </td>
        <td>/</td>
        <td>IdCategorie <br> Categorie</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/years</td>
        <td>Récupère dans la table Historique une liste sans doublons des différentes années dans lesquelles des commandes ont été passées pour remplir les fildset de la page Historique.</td>
        <td>/</td>
        <td>DateCommeande</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/loadingBasket/{IdCommande}</td>
        <td>Récupère toutes les articles de la table Commandes qui ont pour idCommande {IdCommande}. </td>
        <td>idCommande</td>
        <td>IdCommande <br> IdProduit <br> Quatntite <br></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/filterNom</td>
        <td>Récupère une liste sans doublons du Nom de tous les clients enregistrés sur le site pour la page Communauté.</td>
        <td>/</td>
        <td>Nom</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/filterVille</td>
        <td>Récupère une liste sans doublons des Villes de tous les clients enregistrés sur le site pour la page Communauté.</td>
        <td>/</td>
        <td>Ville</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/usersstatus/{status}</td>
        <td>Récupère les informations dans la table client, où le status vaut {status} </td>
        <td>Status </td>
        <td>Nom <br> Prenom <br> Ville <br> GSM <br> Mail <br> Status <br></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/usersville/{Ville}</td>
        <td>Récupère les informations dans la table client, où la ville vaut {ville}</td>
        <td> Ville</td>
        <td>Nom <br> Prenom <br> Ville <br> GSM <br> Mail <br> Status <br></td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/api/changingquantity</td>
        <td>Change la quantitée d'un aliment dans la table commande si celui si a déjà été ajouté à la table dans le cadre de la même commande. </td>
        <td>IdCommande <br> IdProduit <br></td>
        <td>OkPacket ([[*|https://dev.mysql.com/doc/internals/en/packet-OK_Packet.html]])</td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/api/status</td>
        <td>Change le status d'un client de blacklisté à dé-blacklisté ou l'inverse lorsque le patron clique sur un bouton.</td>
        <td> Status <br> IdClient <br></td>
        <td> OkPacket ([[*|https://dev.mysql.com/doc/internals/en/packet-OK_Packet.html]])</td>
    </tr>
    <tr>
        <td>POST</td>
        <td>/api/comment/td>
        <td>Ajoute les commentaires que le patron fait sur ses clients à la table commentaire </td>
        <td>IdClient <br> Commentaire <br></td>
        <td>OkPacket ([[*|https://dev.mysql.com/doc/internals/en/packet-OK_Packet.html]])</td>
    </tr>
    <tr>
        <td>POST</td>
        <td>/api/intermediateBasket</td>
        <td>Ajoute les articles dans la table commande lorsqu'ils passent de la quantité 0 à 1. </td>
        <td>IdCommande <br> IdProduit <br> Quantite</td>
        <td>OkPacket ([[*|https://dev.mysql.com/doc/internals/en/packet-OK_Packet.html]])</td>
    </tr>
    <tr>
        <td>DELETE</td>
        <td>/api/comment</td>
        <td>Supprime les commentaires que le patron a fait sur un client losque le patron clique sur un bouton.</td>
        <td>commentaire <br> idClient</td> 
        <td>OkPacket ([[*|https://dev.mysql.com/doc/internals/en/packet-OK_Packet.html]])</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/avis</td>
        <td>Permet d'afficher les avis des clients et leur prénom</td>
        <td>/</td>
        <td>Renvoie {Prénom:"", avis:""}</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/age-stat</td>
        <td>Renvoie le nombre de clients des différents âges</td>
        <td>/</td>
        <td>renvoie {Age:"", nombre:""}</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/genre-stat</td>
        <td>Renvoie le nombre de clients des différent genre</td>
        <td>/</td>
        <td>renvoie {Age:"", nombre:""</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/localisation-stat</td>
        <td>Renvoie le nombre de clients des différentes villes</td>
        <td>/</td>
        <td>renvoie une liste d'objets qui ont comme clés le nom de la ville et le nombre</td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/api/users/{IdClient}/comment</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>POST</td>
        <td>/api/newsletter</td>
        <td>Envoie une newsletter aux clients ayant coché la case "newsletter"</td>
        <td></td>
        <td>{Status: succes}</td>
    </tr>
</table>


<h6>Les sources peuvent être retrouvées [[ici|https://github.com/Youichii/Dev-Web-III---Projet/wiki/Sources#api]]</h6>