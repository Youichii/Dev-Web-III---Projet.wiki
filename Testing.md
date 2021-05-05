# Outils utilisés

## React - Jest

Pour le testing de notre application nous avons chacun décidé d'utilisé la librairie de React : _@testing-library/react_ et _@testing-library/jest-dom_ .
Jest est une librairie de test pour les applications React, autrefois externe mais qui fait désormais partie de celle de React.
Ensemble, elles permettent de tester les _components_ que nous avons utilisé dans notre application (leur rendu, leur effet, leur attribut, leur taille,..) ainsi que nos fonction en JS nous permettant de comparer nos _'return'_ . 


On peut également faire des _snapshot_ d'un composant, càd une capture de l'élément souhaité à un moment précis afin de le comparer dans le futur et détecter si des changements ont été effectués dessus par soi-même ou par un membre de l'équipe.


Ensuite, afin de tester notre  _Test Coverage_ il nous suffira de lancer la commande _npm test -- --coverage_ afin d'avoir un aperçu du pourcentage de code testé.


Enfin, pour lancer les tests, il suffit de faire la commande __npm test_ et ensuite appuyé sur _"a"_ pour tous les lancer.
Il également possible de tester l'API avec ces libraires mais Postman est plus adapté dans ce cas.

## Postman

Pour les tests d'intégrations de l'API, nous utiliserons l'application Postman. Nous démarrerons notre serveur et lancerons un liste de tests sur plusieurs requêtes pour montrer notre maîtrise du testing. Dans Postman, nous verrons directement le résultat fourni sans modifier nos données présentes dans la DB. On peut choisir parmi une liste de _snippets_ (= fragments) qui permettent de réaliser des tests préconçu sur nos requêtes.


# Réalisation

## Tests unitaires

Une majeure partie de nos components ont été testés. Au niveau de leur rendu sur la page, de leur correspondance quant à leurs noms d'attribut (default.props / paramètres définis) et du retour de leur fonction (si ils en possèdent et qu'elles n'impliquent pas l'API). Nous avons également réalisé un Snapshot de plusieurs d'entre eux, permettant d'enregistrer dans un sous dossier du _Current directory_ , un fichier texte qui affiche le code html du _component_ lorsque le snapshot à été réalisé, on peut ensuite comparer ce snapshot à plusieurs autres snapshots pour comparer les codes HTML et voir quelles modifications auraient été apportées.

Nous avons ensuite vérifié les _tests coverage_ des tests effectués et ils sont situés dans les 80% en moyenne.

## Tests d'intégration

Ces tests ont été réalisés dans Postman. Grâce à une fonctionnalité de l'application, nous pouvons choisir la requête que nous voulons et dans la partie _"test"_ . Nous avons donc testé le _status code_ retourné par la requête (validé à chaque fois) ainsi que le JSON retourné. Nous avons testé une dizaine d'API, avec tous des tests concluants.

## Tests End 2 End

//à faire