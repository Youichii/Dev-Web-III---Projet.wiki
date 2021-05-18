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
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/users/{IdClient}/address</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/orders</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/hours</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/orders/users/{IdClient}</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/api/orders/{IdCommande}/foods/{IdProduit}</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/api/orders/states</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/api/orders</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>DELETE</td>
        <td>/api/orders</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>POST</td>
        <td>/api/users</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/connect-users/{mail}/{pwd}</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/connexion</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/deconnexion</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>POST</td>
        <td>/api/valider_commande</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>POST</td>
        <td>/api/commande_prete</td>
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
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/client/{IdClient}</td>
        <td></td>
        <td></td>
        <td></td>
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
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/api/client/mail</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/api/client/phone</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/api/client/adress</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/api/client/username</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/api/coord/horaires</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/api/coord/mail</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/api/coord/tel</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/api/coord/address</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>POST</td>
        <td>/api/menu</td>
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
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/users</td>
        <td>200</td>
        <td>Récupère toutes les informations des clients inscrit sur le site pour remplir la page communauté. </td>
        <td></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/comment</td>
        <td>200</td>
        <td>Récupère tous les commentaire fait sur tous les clients par le patron.</td>
        <td></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/menu</td>
        <td>200</td>
        <td>Récupère l'ensemble du contenu de la table Menu pour remplir la page Menu.</td>
        <td></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/historical</td>
        <td>200</td>
        <td>Récupère l'ensemble du contenu de la table Historique pour remplir la page Historique. </td>
        <td></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/usernom/{Nom}</td>
        <td>200</td>
        <td>Récupère les informations dans la table client, où le Nom vaut {Nom}.</td>
        <td></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/categories</td>
        <td>200</td>
        <td>Récupère les catégories de la page catégorie afin de remplir les fieldset de la page Menu. </td>
        <td></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/years</td>
        <td>200</td>
        <td>Récupère dans la table Historique une liste sans doublons des différentes années dans lesquelles des commandes ont été passées pour remplir les fildset de la page Historique.</td>
        <td></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/loadingBasket/{IdCommande}</td>
        <td>200</td>
        <td>Récupère toutes les articles de la table Commandes qui ont pour idCommande {IdCommande}. </td>
        <td></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/filterNom</td>
        <td>200</td>
        <td>Récupère une liste sans doublons du Nom de tous les clients enregistrés sur le site pour la page Communauté.</td>
        <td></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/filterVille</td>
        <td>200</td>
        <td>Récupère une liste sans doublons des Villes de tous les clients enregistrés sur le site pour la page Communauté.</td>
        <td></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/usersstatus/{status}</td>
        <td>200</td>
        <td>Récupère les informations dans la table client, où le status vaut {status} </td>
        <td></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/usersville/{Ville}</td>
        <td>200</td>
        <td>Récupère les informations dans la table client, où la ville vaut {ville}</td>
        <td></td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/api/changingquantity</td>
        <td>200</td>
        <td>Change la quantitée d'un aliment dans la table commande si celui si a déjà été ajouté à la table dans le cadre de la même commande. </td>
        <td></td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/api/status</td>
        <td>200</td>
        <td>Change le status d'un client de blacklisté à dé-blacklisté ou l'inverse lorsque le patron clique sur un bouton.</td>
        <td></td>
    </tr>
    <tr>
        <td>POST</td>
        <td>/api/comment</td>
        <td>200</td>
        <td>Ajoute les commentaires que le patron fait sur ses clients à la table commentaire </td>
        <td></td>
    </tr>
    <tr>
        <td>POST</td>
        <td>/api/intermediateBasket</td>
        <td>200</td>
        <td>Ajoute les articles dans la table commande lorsqu'ils passent de la quantité 0 à 1. </td>
        <td></td>
    </tr>
    <tr>
        <td>DELETE</td>
        <td>/api/comment</td>
        <td>200</td>
        <td>Supprime les commentaires que le patron a fait sur un client losque le patron clique sur un bouton.</td>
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
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/comment</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/pictures</td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/age-stat</td>
        <td></td>
        <td>Renvoie le nombre de clients des différents genres</td>
        <td></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/genre-stat</td>
        <td></td>
        <td>Renvoie le nombre de clients des différent âges</td>
        <td></td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/api/localisation-stat</td>
        <td></td>
        <td>Renvoie le nombre de clients des différentes villes</td>
        <td></td>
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
        <td></td>
        <td></td>
        <td></td>
    </tr>
</table>


<h6>Les sources peuvent être retrouvées [[ici|https://github.com/Youichii/Dev-Web-III---Projet/wiki/Sources#api]]</h6>