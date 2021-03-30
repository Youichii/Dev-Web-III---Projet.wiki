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
        <th>Code de retour</th>
        <th>Description brève</th>
    </tr>
    <tr>
        <td>GET</td>
        <td>/opinions</td>
        <td>200 OK</td>
        <td>Récupérer les commentaires des clients</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/pictures</td>
        <td>200 OK</td>
        <td>Récupérer les photos de nourriture</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/menu</td>
        <td>200 OK</td>
        <td>Récupérer les différents composants du <br> menu</td>
    </tr>
    <tr>
        <td>POST</td>
        <td>/add?id={}</td>
        <td>201 Created</td>
        <td>Ajouter un élément du menu au panier</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/loading-basket?user={}</td>
        <td>200 OK</td>
        <td>Récupérer les aliments sélectionnés par le <br> client</td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/quantity</td>
        <td>201 Created</td>
        <td>Modifier la quantité d'un article sélectionné <br> par le client</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/validation</td>
        <td>200 OK</td>
        <td>Valider la commande sélectionnée</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/informations?id={}</td>
        <td>200 OK</td>
        <td>Récupérer les informations à propos d'un client</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/opinions</td>
        <td>200 OK</td>
        <td>Récupérer les commentaires des clients</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/verify-newuser</td>
        <td>200 OK</td>
        <td>Vérifier que l'adresse mail n'existe pas déjà <br> lors de l'inscription</td>
    </tr>
    <tr>
        <td>POST</td>
        <td>/user?name={} <br> &firstname={}&address={} <br> &birthday={}&phone={} <br> &mail={}&sexe={}&mdp={}</td>
        <td>200 OK</td>
        <td>Ajouter un utilisateur</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/verify-user</td>
        <td>200 OK</td>
        <td>Vérifier les identifiants du client lors de sa <br> connexion</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/informations</td>
        <td>200 OK</td>
        <td>Récupérer les informations du restaurant <br> (préciser?)</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/orders</td>
        <td>200 OK</td>
        <td>Récupérer les différents types de commandes <br> (à faire, en cours, et envoyées)</td>
    </tr>
    <tr>
        <td>POST</td>
        <td>/new-table?new={} <br> &id-command={}</td>
        <td>201 Created</td>
        <td>Ajout d'une nouvelle commande, avec les <br> informations nécessaires (commande + informations client)</td>
    </tr>
    <tr>
        <td>DELETE</td>
        <td>/old-table?old={} <br> &id-command={}</td>
        <td>204 No Content</td>
        <td>Suppression d'une ancienne commande</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/history</td>
        <td>200 OK</td>
        <td>Récupérer l'historique de toutes les commandes</td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/new-timetable</td>
        <td>201 Created</td>
        <td>Modification de l'horaire du site</td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/new-distance</td>
        <td>201 Created</td>
        <td>Modification du rayon de livraison du site</td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/new-food?id={} <br> &name={}&price={} <br> &desc={}</td>
        <td>201 Created</td>
        <td>Modification des plats du site</td>
    </tr>
    <tr>
        <td>DELETE</td>
        <td>/old-menu?id={}</td>
        <td>204 No Content</td>
        <td>Suppression d'un plat du restaurant</td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/new-pictures?id={}</td>
        <td>201 Created</td>
        <td>Modification des photos du restaurant</td>
    </tr>
    <tr>
        <td>DELETE</td>
        <td>/old-picture?id={}</td>
        <td>204 No Content</td>
        <td>Suppression d'une photo du restaurant</td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/new-contact</td>
        <td>201 Created</td>
        <td>Modification du contact du site</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/age-stat</td>
        <td>200 OK</td>
        <td>Récupérer les statistiques à propos de l'âge</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/localisation-stat</td>
        <td>200 OK</td>
        <td>Récupérer les statistiques à propos de la <br> localisation</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/sexe-stat</td>
        <td>200 OK</td>
        <td>Récupérer les statistiques à propos du sexe</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/community</td>
        <td>200 OK</td>
        <td>Récupérer les informations publiques de tous les <br> comptes clients</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/client-filter</td>
        <td>200 OK</td>
        <td>Récupérer un certains groupe de clients sur base <br> du filtre imposé</td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>/client-update</td>
        <td>201 Created</td>
        <td>Ecriture d'un commentaire à propos d'un client</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>/private</td>
        <td>200 OK</td>
        <td>Récupérer les informations privées d'un client</td>
    </tr>
</table>


<h6>Les sources peuvent être retrouvées [[ici|https://github.com/Youichii/Dev-Web-III---Projet/wiki/Sources#api]]</h6>