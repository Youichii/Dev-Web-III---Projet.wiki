# Workflow Git

Le workflow git choisi par l'équipe s'appelle **Git Feature Branch Workflow**. <br>
Cela consiste à créer une branche dédiée pour chaque fonctionnalité sur laquelle un développeur doit travailler. Lorsque la fonctionnalité est terminée, le développeur peut alors fusionner sa branche respective avec la branche principale (master dans notre cas).

![](https://github.com/Youichii/Dev-Web-III---Projet/blob/main/informations%20projet/images/WorkflowGit.PNG)

Il est important que les branches de fonctionnalitées aient des noms descriptifs, pour donner un objectif clair et très ciblé à chaque branche.

<br>
Cette encapsulation permet à plusieurs développeurs de travailler facilement sur une fonctionnalité particulière sans perturber la base de code principale. On peut travailler sur le code sans avoir à se soucier des conflits de code. Cela signifie également que la branche principale ne contiendra jamais de code cassé, ce qui est un avantage considérable pour les environnements d'intégration continue.

<br><br>
De plus, nous avons décidé de créer un "Draft Pull Request" lorsque la branche est initialisée. Cela signifie que la branche ne peut pas être fusionnée avec la branche principale tant qu'elle n'est pas marquée "Ready for review" par la personne responsable. Lorsque la fonctionnalité est prête, il suffit alors de changer l'état en "Ready for review", ensuite de cliquer sur "Merge Pull Request" et de l'accompagner d'un commentaire.


<details>
<summary>Fonctionnalités</summary>

* 1. Banner ------------------ MERGE - FINIE
* 2. BannerPatron ------------ MERGE - FINIE
* 3. CarteRestaurant --------- MERGE - FINIE
* 4. Communauté -------------- MERGE - FINIE
* 5. Connexion --------------- MERGE - FINIE
* 6. Historique -------------- MERGE - FINIE
* 7. Informations-HTML ------- MERGE - FINIE
* 8. Inscription ------------- MERGE - FINIE
* 9. Newsletter -------------- MERGE - FINIE
* 10. PageStaff -------------- MERGE - FINIE
* 11. Panier ----------------- MERGE - FINIE
* 12. ProfilPrive-HTML ------- MERGE - FINIE
* 13. Statistiques ----------- MERGE - FINIE
* 14. CorrectionMerge -------- MERGE - FINIE
* 15. Accueil ---------------- MERGE - FINIE
* 16. Communautee_Refactoring  MERGE - FINIE
* 17. Menu_Refactoring ------- MERGE - FINIE
* 18. Navlinks --------------- A FAIRE
* 19. Refactoring ------------ MERGE - FINIE
* 20. ReglesLegales ---------- MERGE - FINIE
* 21. Testing ---------------- JAMAIS MERGER
* 22. ValidationMail --------- MERGE - FINIE
* 23. ConnexionCookie -------- MERGE - FINIE
* 24. Deploiement ------------ JAMAIS MERGER
* 25. Déploiement ------------ JAMAIS MERGER
* 26. Historique_Refactoring - MERGE - FINIE
* 27. Cookies_ProfilPrive ---- MERGE - FINIE
* 28. TestDeploiement -------- JAMAIS MERGER
* 29. BanniereCookie --------- MERGE - FINIE
* 29. LienInterpage ---------- MERGE - FINIE
* 30. DocString
* 31. RefactoringBanner

</details>


[[Sources|https://github.com/Youichii/Dev-Web-III---Projet/wiki/Sources#workflow-git]]
