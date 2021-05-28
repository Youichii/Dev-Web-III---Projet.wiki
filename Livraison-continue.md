# DevOps

Afin de remplir mes critères de la livraison continue, l'équipe doit pouvoir apporter tous types de modification à la demande et ce de façon rapide et sécurisé.

## Automatisation des tests

### Test unitaires et intégrations

Nous avons établi un ensemble de tests unitaires. Tous les test passent et nous avons une couverture de 100%. Les test d'intégrations sont ensuite fait avec l'outils Jenkins. Ces tests testent des ensembles de code.

## Développement à branche unique

Chaque fonctionnalité a sa propre branche. Une fois les fonctionnalités terminées, elles sont merge dans une seule et unique branche main. L'équipe s'assure que cette branche est toujours à 100% fonctionnelle avec l'entièreté du code et qu'elle ne présente aucun dysfonctionnement. C'est cette branche main qui utilisée lors du déploiement du site. 
