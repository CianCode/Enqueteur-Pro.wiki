Cahier des charges pour un système qui facilite les enquête criminelle

Mr. Scott Détective

Date : 18/10/2024

## 1. Présentation du client

Mr. Scott Détective est l'enquêteur principal à Cyberville, une ville qui, malheureusement, regorge de crimes complexes. Son rôle est de diriger des enquêtes criminelles, mais ces dernières années, ça devient de plus en plus difficile de gérer les preuves, les suspects, et toutes les informations. Son objectif est simple : trouver un moyen plus efficace de centraliser et organiser tout ça pour son équipe et lui même.

## 2. Présentation du projet

Mr. Détective désire un système sécurisé permettant de suivre l'évolution des enquêtes, de collecter et analyser les preuves sans dépendance à Internet, garantissant ainsi l'absence de fuites de données. Ce système doit être simple d'utilisation pour des utilisateurs non experts en technologie, tout en assurant une traçabilité complète. L'objectif est de centraliser l'information afin d'éviter toute perte de données cruciales et d'accélérer la résolution des affaires en ayant un accès rapide et efficace à toutes les preuves.

## 3. Objectifs du projet

L'objectif principal est d'optimiser la gestion des enquêtes criminelles en apportant une solution adaptée aux besoins de Cyberville. Face à un volume important de preuves à analyser, de suspects à identifier, et de témoins à contacter, il est essentiel d'assurer une organisation rigoureuse de toutes ces informations. Ce projet vise à structurer et centraliser les données pour permettre une meilleure efficacité dans le traitement des affaires, tout en garantissant une gestion fluide et sécurisée des preuves et des processus d'enquête.

## 4. Parties prenantes

* Client : Mr. Scott Détective
* Prestataires : JONES Cian - NARCISI Emmanuel - ROGIER Noah
* Utilisateurs : Mr. Détective (enquêteur principal) ainsi que son équipe

## 5. Types d’utilisateurs et leurs rôles

#### Enquêteurs
* Ils gèrent les affaires au quotidien : ajoutent des preuves, des suspects, suivent les enquêtes, et génèrent des rapports.

#### Superviseurs
* Ils valident les étapes importantes des enquêtes, clôturent les affaires, et contrôlent les rapports d’enquête.

#### Experts scientifiques
* Ils analysent les preuves spécifiques et fournissent des résultats détaillés pour soutenir l'enquête.


#### Administrateurs système
* Ils gèrent la sécurité, les niveaux d’accès, et assurent la maintenance du système pour qu'il fonctionne sans problème.

## 6. Fonctionnalités

### Gestion des affaires criminelles

* **Priorité :** Très haute

* **Utilisateurs :**
   * Enquêteurs : Ils ajoutent les preuves, consultent leur statut, les classent par type.
   * Experts scientifiques : Ils analysent certaines preuves, les commentent, et archivent les résultats après analyse.

* **Fonction :** Créer, modifier, suivre les affaires (type de crime, lieu, statut de l'enquête, date d'ouverture/fermeture).

### Gestion des preuves

* **Priorité :** Très haute

* **Utilisateurs :** 
   * Enquêteurs : Ils ajoutent les preuves, consultent leur statut, les classent par type.
   * Experts scientifiques : Ils analysent certaines preuves, les commentent, et archivent les résultats après analyse.

* **Fonction :** Enregistrer et classer les preuves collectées (biologiques, électroniques, armes, etc.), avec descriptions détaillées.

### Accès sécurisé et journalisation

* **Priorité :** Très haute

* **Utilisateurs :** 
   * Tous les utilisateurs : Enquêteurs, superviseurs, et experts ont chacun des niveaux d’accès définis selon leur rôle.
   * Administrateurs système : Ils s’occupent de la gestion des droits d’accès et de la sécurité.

* **Fonction :** Accès sécurisé avec gestion des rôles et journalisation des actions (qui fait quoi et quand).


### Gestion des suspects et témoins

* **Priorité :** Haute

* **Utilisateurs :** 
   * Enquêteurs : Ils gèrent les informations des suspects et leur lien avec les affaires.
   * Superviseurs : Vérifient et valident les liens suspects/affaires, ajustent les priorités de recherche.

* **Fonction :** Enregistrer et suivre les informations sur les suspects et témoins (nom, description physique, alibis, relations avec l'enquête).

### Recherche et filtres avancés

* **Priorité :** Haute

* **Utilisateurs :** 
   * Enquêteurs : Ils doivent pouvoir retrouver facilement des informations.
   * Superviseurs : Accès à des filtres plus larges pour des analyses globales.

* **Fonction :** Pouvoir rechercher des affaires, preuves, suspects ou témoins via des filtres spécifiques (ex. par crime, localisation, etc.).

### Génération de rapports d’enquête

* **Priorité :** Moyenne

* **Utilisateurs :** 
   * Enquêteurs : Ils peuvent générer des rapports à tout moment.
   * Superviseurs : Ils reçoivent des rapports récapitulatifs à des moments clés (réunions, clôture d’affaires).

* **Fonction :** Créer des rapports automatiques d’avancement avec statistiques (affaires résolues, preuves traitées).

## 7. Exigences non fonctionnelles

### Facilité d'utilisation
Le système doit être simple à prendre en main pour des utilisateurs non techniques, notamment pour les enquêteurs qui ne sont pas experts en informatique. Il doit être intuitif, avec une navigation fluide afin d’éviter toute perte de temps lors de la saisie d’informations. Chaque minute compte lorsqu’on gère une enquête, et un outil complexe risque de ralentir le travail.

### Fiabilité et disponibilité
Le système doit être constamment disponible, sans pannes fréquentes, avec des données toujours accessibles même en cas de coupure ou de maintenance. L'accès à des preuves ou des informations cruciales ne peut pas être compromis, car cela bloquerait une enquête en cours.

### Sécurité des données
Les informations sensibles doivent être protégées contre toute fuite ou accès non autorisé. Il est impératif que les données concernant les suspects, témoins et preuves restent confidentielles, car la moindre faille pourrait compromettre une enquête ou mettre des personnes en danger.

### Performances
Le système doit être capable de traiter rapidement les recherches et requêtes, même lorsque de grandes quantités de données sont en jeu, comme dans le cas de plusieurs affaires ou de centaines de preuves. Les informations doivent être facilement accessibles pour ne pas ralentir le déroulement des enquêtes urgentes.

### Scalabilité
Le système doit être conçu pour évoluer avec le nombre croissant d’affaires et d’utilisateurs, sans perte de performance ou de gestion des données. À mesure que la ville de Cyberville s’étend et que le nombre de crimes augmente, le système doit rester performant même avec une charge de travail multipliée.

### Traçabilité et journalisation
Chaque action effectuée dans le système doit être tracée, de manière à savoir qui a accédé à quelles données, qui a modifié quoi, etc. Cela permet de vérifier l’historique des enquêtes et de s'assurer que toutes les procédures ont été respectées, limitant ainsi les abus et les erreurs.

### Conformité aux lois et régulations
Le système doit respecter les lois locales en matière de protection des données, notamment celles relatives aux suspects, victimes et témoins. Toute faille dans la protection des informations pourrait entraîner des conséquences juridiques et compromettre des enquêtes, il est donc crucial que le système soit conforme à toutes les régulations.

### Temps de réponse aux incidents
En cas de problème, un mécanisme doit être mis en place pour permettre une réaction rapide, que ce soit à travers un support technique ou un protocole de récupération des données. Les enquêtes ne pouvant pas s’interrompre, il est essentiel que le système soit rétabli rapidement en cas d’incident.

## 8. Contraintes
### Charte graphique
Voici les critères qui régissent les aspects visuels de l'interface

* **Simplicité :** interface sobre et épurée, navigation intuitive, accès rapide aux informations sans distractions inutiles.
* **Contraste et lisibilité :** texte clair et très lisible, fort contraste, pour faciliter la lecture même en cas de fatigue ou dans des conditions difficiles.
* **Codes couleur fonctionnels :** code couleur intuitif pour indiquer les statuts des affaires et identifier rapidement les différentes sections (preuves, suspects, etc.).
* **Organisation claire des informations :** informations bien organisées avec des sections distinctes, permettant un accès rapide sans naviguer inutilement.
* **Uniformité :** interface cohérente avec des éléments visuels uniformes (boutons, icônes, menus) pour éviter toute confusion.
* **Utilisation de symboles et icônes :** icônes et symboles clairs pour les actions importantes, facilitant la reconnaissance rapide des fonctions clés.
* **Pas de surcharge visuelle :** éviter la surcharge d’informations à l’écran, avec la possibilité de filtrer pour se concentrer sur l’essentiel.
* **Responsive, mais adapté au bureau :** système responsive, optimisé pour les ordinateurs de bureau, tout en restant utilisable sur tablettes pour le travail sur le terrain.
* **Pas de fioritures :** pas d’animations ou d’effets graphiques inutiles, pour éviter de ralentir le système ou perturber la navigation.

## 9. Budget
Le budget est compris entre 85 000 € et 250 000 € pour l'intégralité du projet, ce qui comprend le développement, l'infrastructure, la sécurité, la formation et la maintenance initiale. À raison de 50 000 € à 150 000 € pour le développement logiciel, cela équivaut à une estimation variant selon la complexité des fonctionnalités et les options choisies.

## 10. Planification
Voici la temporalité idéale précisée par Mr. Détective :

* Analyse et Planification (1 à 2 mois)
* Conception et Prototypage (2 à 3 mois)
* Développement Complet (4 à 6 mois)
* Test et Ajustements (1 à 2 mois)
* Déploiement et Formation (1 mois)
* Suivi et Maintenance (en continu)

Ce planning permettra au système de répondre précisément aux besoins des utilisateurs tout en assurant un développement et une utilisation efficaces.

## 11. Minimum Viable Product
Dans la première version du logiciel, l'accent sera mis sur la gestion des preuves, l'interface utilisateur simplifiée, et les fonctions de base de sécurité, avec la possibilité d'évoluer selon les besoins identifiés lors des premières phases d'utilisation.