# Projet d’Intégration en Sciences, Informatique et Mathématique – Projet

Ce dépôt modèle est le projet de démarrage (starter) pour le **Projet d’Intégration en Sciences, Informatique et Mathématique**. Il est écrit en **Java** et testé avec **Gradle/JUnit**.

## Description du projet

Développer un programme **JavaFX** qui met en œuvre un ou plusieurs concepts de **physique**, de **mathématiques** et/ou de **chimie** vus durant votre programme.

Le programme doit aller chercher les données nécessaires à partir d’une source de données, appliquer une logique de traitement aux données, puis afficher différentes formes de données dans une interface utilisateur, à l’aide d’animations, de formulaires et de graphiques.

Le programme doit respecter les caractéristiques suivantes :

### Concepts

* Met en œuvre au moins un concept de physique, de mathématiques ou de chimie appris dans un des cours. Le concept doit être pertinent et d’une complexité acceptable.

### Interface

* Affiche au moins **deux fenêtres** d’interface utilisateur avec **JavaFX**.
* Affiche soit une **animation** soit un **graphique** (ex. : diagramme à barres, nuage de points, etc.) qui se met à jour dynamiquement selon des paramètres variables.
* La fenêtre doit inclure une **barre de menus** avec des sous-menus, par exemple : **File**, **Edit**, **Settings > Preferences**.

### Paramètres

* Contient au moins un **contrôle d’interface** (UI Control) permettant de modifier un paramètre d’entrée variable qui influence l’animation ou l’affichage des données du graphique. Lorsque la valeur du paramètre change, l’affichage doit se mettre à jour dynamiquement (animation ou données affichées).

### Paramètres de configuration (Settings)

* Comprend une section **« settings »** où au moins **quatre paramètres** sont configurés. L’écran de configuration doit être accessible via le menu. Les paramètres doivent provenir de **trois catégories** :

  * **Paramètres généraux :** par exemple, définir la source de données (ex. : Base de données vs XML), le chemin de certaines ressources (ex. : images), ou autres.
  * **Paramètres d’animation ou de graphique :** paramètres secondaires qui n’affectent pas le concept physique implémenté, par exemple la taille des objets dans l’animation, ou l’orientation du graphique (vertical vs horizontal).
  * **Paramètres de thème :** paramètres qui affectent la mise en page ou le style de l’interface, comme la couleur d’arrière-plan, la taille de police, etc.
* Récupère des données depuis une source de données, par exemple : **base de données**, **XML**, **JSON** ou **Web**.
* Inclut un **bouton d’aide** et un élément de menu **Help** qui affichent une fenêtre décrivant le concept scientifique et la description du projet.

---

## Logistique

1. Les équipes doivent être composées de `minimum 3 étudiants, maximum 4`.
2. Tous les membres de l’équipe doivent être impliqués dans l’ensemble du développement, c’est-à-dire que vous devez comprendre et être capables d’implanter toutes les parties du projet. Ceci servira de base à l’évaluation.
3. Chaque membre de l’équipe doit développer au moins une partie nécessitant une intégration avec l’ensemble du projet; il peut s’agir de l’implantation d’un concept connexe, d’une variation du concept, ou d’un concept indépendant pouvant s’intégrer à ceux des autres membres dans la même application.

---

## Livrable 1

---

Les membres de l’équipe présenteront leurs idées de projet (PowerPoint) ainsi que la description du projet retenu à la classe.

Chaque membre doit réfléchir à une idée de projet et en choisir une, puis travailler avec son équipe pour sélectionner l’idée la plus pertinente/convenable. Dans le PowerPoint de proposition, il doit y avoir un tableau contenant les informations suivantes :

| Idées de projet                                 | Description |
| ----------------------------------------------- | ----------- |
| Nom du membre de l’équipe et Idée de projet 1 : |             |
| Nom du membre de l’équipe et Idée de projet 2 : |             |
| Nom du membre de l’équipe et Idée de projet 3 : |             |
| Nom du membre de l’équipe et Idée de projet 4 : |             |
| Idée de projet retenue et justification :       |             |

La description suivante doit être incluse dans le PowerPoint :

### Concept

* Décrivez le(s) concept(s) de physique, de mathématiques et/ou de chimie à la base du projet.

### Aspects du concept

* Identifiez et listez les principaux aspects du concept : le problème visé, la solution proposée, la catégorie de solution parmi d’autres approches possibles.
* Indiquez les paramètres variables possibles qui contrôleraient l’interface utilisateur et l’animation du concept.

### Entrées typiques

* Décrivez les entrées typiques nécessaires au fonctionnement de la solution appliquant le concept.

### Sortie attendue

* Décrivez la sortie attendue, l’apparence de l’interface utilisateur et ce qu’elle permettra à l’utilisateur de faire.

### Faisabilité

* Listez les éléments JavaFX et les composantes d’implantation que vous prévoyez utiliser pour réaliser le projet.
* Justifiez la faisabilité en termes d’échéancier et de répartition des tâches dans l’équipe.

### Partie individuelle

* Pour chaque membre, décrivez sa partie individuelle et comment elle s’intégrera au projet global avec les parties des autres membres.

Pour ce livrable, vous serez évalués selon la grille suivante **(5 %)** :

* Faisabilité – 1 %
* Pertinence – 1 %
* Complétude de la description du projet – 3 %

---

## Livrable 2

---

Les membres de l’équipe présenteront leur plan de projet (PowerPoint) à la classe.

Pour ce livrable, les tâches suivantes seront réalisées :

### Découpage des tâches, échéancier et assignation des tâches

* Créez un tableau et identifiez les tâches / histoires utilisateur à implanter, attribuez-les à un membre de l’équipe et estimez leur durée.
* Créez un tableau Kanban Jira et ajoutez tous les membres de l’équipe au tableau.

### Diagramme de classes

* Incluez un diagramme de classes présentant les classes clés que vous allez implanter.

### Grille d’exemples de données d’entrée et de sortie

* Incluez une grille montrant des valeurs d’entrée et leurs valeurs de sortie correspondantes qui serviront à démontrer le fonctionnement du programme.

### Wireframes et maquettes

* Incluez des wireframes de l’interface utilisateur.

Vous pouvez utiliser des outils comme Moqups ou Figma pour créer la maquette et le wiring.

Il est important que l’interface utilisateur comporte une zone où des données importantes sont affichées afin que l’utilisateur comprenne ce qu’il regarde. Cela inclut un titre clair et des valeurs de données à jour, reflétées dans la zone d’animation ou de graphique.

### Rapport de sprint

* Incluez une capture d’écran du tableau Jira à la fin du sprint.
* Créez un tableau pour toute l’équipe indiquant les histoires commencées durant le sprint et celles complétées.

Créez aussi un tableau pour chaque membre indiquant les histoires reçues, complétées, reportées, et bloquées.

Exemple :

Sprint 1 – Adin Ashby

| Histoires reçues          | Histoires complétées      | Histoires reportées       | Histoires bloquées   |
| ------------------------- | ------------------------- | ------------------------- | -------------------- |
| VC-1 Histoire fictive (2) | VC-1 Histoire fictive (2) | VC-3 Histoire fictive (3) |                      |
| VC-3 Histoire fictive (3) | VC-7 Histoire fictive (1) |                           |                      |
| VC-7 Histoire fictive (1) |                           |                           |                      |
| **Total points : 6**      | **Total points : 3**      | **Total points : 3**      | **Total points : 0** |

Pour ce livrable, vous serez évalués selon la grille suivante **(10 %)** :

* Découpage correct des tâches – 2 %
* Pertinence/adéquation des diagrammes de conception – 3 %
* Complétude des informations fournies – 2 %
* Wireframes et maquettes – 3 %

---

## Livrable 3

---

### Partie 1

Remettre l’implantation de l’interface utilisateur, avec le plus d’éléments graphiques possible représentant l’ensemble des fonctionnalités. L’interface peut être un squelette qui ne fournit pas encore toutes les fonctionnalités.

Pour cette partie, vous serez évalués selon la grille suivante **(10 %)** :

* Conception appropriée de l’interface utilisateur – 7 %
* Considération raisonnable de l’expérience utilisateur (UX) – 3 %

### Partie 2

Remettre le code source incluant tous les éléments nécessaires pour exécuter l’application. La version Partie 2 (Bêta) doit contenir le plus de fonctionnalités complètes possible; il est acceptable qu’elle contienne des bogues ou des fonctionnalités non fonctionnelles.

Pour cette partie, vous serez évalués selon la grille suivante **(20 %)** :

* Application adéquate des principes de programmation orientée objet – 5 %
* Sélection et implantation correctes des algorithmes – 5 %
* Traitement et validation corrects des données d’entrée – 2 %
* Traitement et formatage corrects des données de sortie – 2 %
* Implantation correcte du concept choisi ou du flux de travail derrière la logique applicative, produisant des résultats adéquats – 6 %

### Partie 3

Remettre le code source final, prêt pour la production, incluant tous les éléments nécessaires pour empaqueter ou exécuter l’application. La version finale doit être sans erreur et inclure toutes les fonctionnalités complètes. Vous devez aussi remettre un paquet déployable permettant d’exécuter le programme; si Java est utilisé, cela correspond à un fichier **JAR** incluant toutes les ressources nécessaires à l’exécution.

Pour cette partie, vous serez évalués selon la grille suivante **(25 %)** :

* Implantation complète de toutes les fonctionnalités requises – 5 %
* Le programme s’exécute sans erreur et toutes les fonctionnalités sont utilisables – 3 %
* Suite de tests appropriée – 3 %
* Sécurité de l’application (ex. fonctionnalité de connexion, etc.) – 2 %
* Un paquet déployable est créé et s’exécute correctement sans étapes d’installation supplémentaires – 5 %
* Documentation technique et guide d’utilisation – 2 %

Dans la présentation, les points suivants seront également évalués :

* Objectifs du projet, concept, ou flux de travail derrière la logique applicative, besoins visés et fonctionnalités développées – 3 %
* Défis rencontrés et solutions – 1 %
* Leçons apprises – 1 %

---

## Rapports PCA

---

`Les rapports PCA doivent être remis individuellement via Omnivox.` Un portail de remise sera créé dans la section Devoirs d’Omnivox.

Remettez les rapports suivants en format PDF :

1. Un rapport de **2 à 3 pages**, rédigé individuellement par chaque étudiant, évaluant sa performance et sa contribution au projet, ainsi que la participation des autres membres de l’équipe.
2. Un rapport de **2 à 4 pages**, rédigé individuellement, résumant :
   a. l’approche retenue pour le projet interdisciplinaire;
   b. la contribution de chaque discipline du programme 200.C1 à la solution;
   c. les défis rencontrés et les stratégies utilisées pour résoudre ces défis;
   d. les forces, faiblesses, ainsi que les conséquences et l’impact du projet.
3. Un texte d’une **demi-page**, rédigé en **français**, décrivant le projet.

---

## Grille d’évaluation globale du PCA

| CRITÈRES                                                                         | TRÈS COMPÉTENT                                                                                                                                                                           | COMPÉTENT                                                                                                                                                                      | COMPÉTENT, AVEC SOUTIEN                                                                                                                                                     | PAS ENCORE COMPÉTENT                                                                                                                                                |
| -------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Gestion de projet**                                                         | Élabore un plan de projet très structuré et gère l’échéancier; toutes les tâches sont terminées à temps.                                                                                 | Élabore un plan structuré et gère généralement bien l’échéancier; la plupart des tâches sont terminées à temps.                                                                | Nécessite du soutien pour élaborer un plan et gérer l’échéancier efficacement; la plupart des tâches sont terminées dans un délai acceptable.                               | Ne parvient pas à découper les tâches et à terminer les tâches dans un délai acceptable.                                                                            |
| **2. Conception de la solution**                                                 | Produit des conceptions avec des notations standard, selon les patrons appris, pouvant servir de base à l’implantation.                                                                  | Produit des conceptions avec quelques erreurs, en notations standard et selon les patrons appris; utilisables après quelques itérations correctives.                           | Nécessite du soutien; produit des conceptions qui comportent encore des erreurs; utilisables après plusieurs itérations correctives.                                        | Ne produit pas des conceptions adéquates; ne peut pas servir de base à l’implantation.                                                                              |
| **3. Alignement des concepts scientifiques avec les objectifs de programmation** | Implante un algorithme optimisé, de complexité optimale, basé sur un concept scientifique.                                                                                               | Implante un algorithme efficace, de complexité modérée, basé sur un concept scientifique.                                                                                      | Implante, avec du soutien, un algorithme efficace, de complexité modérée, basé sur un concept scientifique.                                                                 | Ne parvient pas à implanter un algorithme de complexité modérée basé sur un concept scientifique.                                                                   |
| **4. Implantation**                                                              | Implante un code bien structuré, complet comme prévu et sans erreur.                                                                                                                     | Implante un code structuré nécessitant des ajustements, incomplet comme prévu, ou comportant quelques erreurs.                                                                 | Nécessite du soutien pour implanter un code structuré, incomplet comme prévu et comportant des erreurs.                                                                     | Ne parvient pas à implanter un code structuré et complet; le programme contient des erreurs majeures.                                                               |
| **5. Compétences en tests et dépannage**                                         | Démontre d’excellentes compétences de dépannage en localisant, identifiant, corrigeant et documentant avec précision les bogues et les implantations erronées de concepts scientifiques. | Démontre des compétences de dépannage en localisant, identifiant, corrigeant et documentant avec précision les bogues et les implantations erronées de concepts scientifiques. | Nécessite du soutien pour dépanner en localisant, identifiant, corrigeant et documentant avec précision les bogues et les implantations erronées de concepts scientifiques. | Ne parvient pas à dépanner en localisant, identifiant, corrigeant et documentant avec précision les bogues et les implantations erronées de concepts scientifiques. |
| **6. Documentation technique**                                                   | Présente une documentation technique très efficace, claire, concise et structurée, avec une terminologie appropriée.                                                                     | Présente une documentation technique efficace, claire, concise et structurée, avec une terminologie appropriée.                                                                | Doit améliorer la clarté et l’efficacité de la documentation technique.                                                                                                     | Ne présente pas une documentation technique claire et efficace.                                                                                                     |
| **7. Communication écrite et orale en français / anglais**                       | Démontre de très fortes habiletés de communication écrite et orale dans les deux langues; transmet l’information efficacement.                                                           | Démontre des habiletés adéquates; transmet l’information avec une certaine clarté.                                                                                             | Doit améliorer la communication écrite ou orale dans l’une des deux langues; manque de clarté.                                                                              | Ne démontre pas des habiletés satisfaisantes dans les deux langues; manque de clarté.                                                                               |
| **8. Autoévaluation**                                                            | Réfléchit à ses connaissances et compétences; démontre une pensée critique; atteint les objectifs et gère bien le stress.                                                                | Réfléchit à ses connaissances et compétences; pense de façon critique pour atteindre les objectifs et gérer le stress.                                                         | Nécessite une rétroaction externe pour évaluer correctement son niveau de connaissances et de compétences.                                                                  | Ne démontre pas la capacité de réfléchir à ses connaissances, compétences et gestion du stress.                                                                     |

---

## Critères de réussite du cours

## Explications de la grille

Certains critères sont considérés **fondamentaux**, puisqu’ils représentent des aspects essentiels du PCA et sont déterminants pour sa réussite. Les critères qui constituent cette base sont :

* **Conception de la solution :** évalue la capacité de l’étudiant à analyser un problème et à concevoir une solution correspondante en s’appuyant sur des concepts scientifiques et de programmation.
* **Alignement des concepts scientifiques avec les objectifs de programmation :** évalue la capacité de l’étudiant à intégrer ses connaissances en sciences et en informatique par le développement de solutions de programmation appliquées à des concepts scientifiques.
* **Implantation :** mesure la capacité de l’étudiant à appliquer des concepts en informatique dans l’implantation d’une application logicielle entièrement fonctionnelle.
* **Compétences en tests et dépannage :** évalue la capacité de l’étudiant à valider adéquatement le fonctionnement d’une implantation logicielle et à repérer, corriger et documenter les dysfonctionnements.

Ces critères fondamentaux sont directement liés aux objectifs du programme et assurent l’alignement avec le profil de sortie.

**Règles de réussite/échec (PASS/FAIL) :**

* `Exigence minimale : si un étudiant obtient la mention « Compétent » pour au moins un des critères fondamentaux, et la mention « Compétent, avec soutien » pour les autres critères fondamentaux, l’étudiant réussit le PCA.`
* `Si un étudiant obtient la mention « Pas encore compétent » pour au moins un des critères fondamentaux et la mention « Pas encore compétent » pour tout autre critère, l’étudiant échoue au PCA.`
