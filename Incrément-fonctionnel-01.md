# Incrément Fonctionnel - Gestion des Enquêtes Criminelles

## Description du projet

Ce projet vise à développer une application de gestion d’enquêtes criminelles pour aider les enquêteurs à centraliser et organiser les informations relatives aux enquêtes. L'application permet de suivre l'évolution des enquêtes, de collecter et analyser les preuves, de gérer les personnes impliquées (suspects, témoins, victimes) et de générer des rapports d'enquête. L’objectif principal est d’offrir une solution intuitive et sécurisée, capable de traiter un grand volume d'informations tout en garantissant la confidentialité des données.

---

## Gestion des Enquêtes

- **En tant qu’enquêteur**, je veux pouvoir ajouter une nouvelle enquête avec les informations essentielles et consulter la liste des enquêtes en cours et passées afin de suivre efficacement l’état des investigations.

### Modifications apportées

- **Base de données** : Ajout de la table `Investigation` pour gérer les enquêtes, avec des informations sur le nom de l'enquête, le type de crime, le statut et les dates d'ouverture et de clôture.
- **Controllers** : La classe [`InvestigationController`](https://github.com/CianCode/Enqueteur-Pro/blob/main/src/controllers/investigation_controller.py) a été implémentée avec les méthodes pour ajouter, supprimer, mettre à jour et lister les enquêtes.
- **Interface** : Ajout d’une section dans l'interface permettant d’afficher la liste des enquêtes et d’accéder aux détails de chaque enquête.

---

## Gestion des Preuves

- **En tant qu’enquêteur**, je veux pouvoir ajouter des preuves à une enquête afin de centraliser les informations essentielles à la résolution des cas.
- **En tant qu’expert scientifique**, je veux pouvoir analyser et commenter les preuves afin de fournir des informations cruciales pour l’enquête.

### Modifications apportées

- **Base de données** : Ajout des tables `Evidence` et `TypeEvidence` pour gérer les preuves, avec une référence aux enquêtes.
- **Controllers** : La classe [`EvidenceController`](https://github.com/CianCode/Enqueteur-Pro/blob/main/src/controllers/evidence_controller.py) a été implémentée avec les méthodes pour ajouter, supprimer, mettre à jour et lister les preuves.
- **Interface** : Ajout d’une section dans l'interface permettant de visualiser les preuves associées à une enquête et d’ajouter de nouvelles preuves.

---

## Gestion des Personnes

- **En tant qu’enquêteur**, je veux pouvoir enregistrer des informations sur les suspects, témoins et victimes afin d’avoir une vue d’ensemble des personnes impliquées dans une enquête.
- **En tant que superviseur**, je veux pouvoir valider les informations des personnes impliquées dans une enquête afin d’assurer la qualité des données.

### Modifications apportées

- **Base de données** : Ajout des tables `Person`, `TypePersonne` pour gérer les personnes (suspects, témoins, victimes) et leur type, ainsi qu’une relation avec les enquêtes.
- **Controllers** : La classe [`PersonneController`](https://github.com/CianCode/Enqueteur-Pro/blob/main/src/controllers/personne_controller.py) a été implémentée avec les méthodes pour ajouter, supprimer, mettre à jour et lister les personnes associées à une enquête.
- **Interface** : Ajout d’une section dans l'interface permettant de visualiser et de gérer les personnes associées à une enquête.

---

## Gestion des Rapports

- **En tant qu’enquêteur**, je veux pouvoir générer des rapports à chaque étape importante de l’enquête afin de documenter l’évolution de l’affaire.
- **En tant que superviseur**, je veux pouvoir consulter les rapports pour valider la progression de l’enquête.

### Modifications apportées

- **Base de données** : Ajout de la table `Report` pour générer des rapports relatifs aux enquêtes.
- **Controllers** : La classe [`ReportController`](https://github.com/CianCode/Enqueteur-Pro/blob/main/src/controllers/report_controller.py) a été implémentée avec les méthodes pour ajouter, supprimer, mettre à jour et lister les rapports.
- **Interface** : Ajout d’une section dans l'interface permettant de visualiser les rapports associés à une enquête et d’ajouter de nouveaux rapports.

---

## Synchronisation de l’interface

- **En tant qu’utilisateur**, je veux que l’interface s’actualise automatiquement après chaque action afin d’éviter les erreurs et de voir les modifications en temps réel.

### Modifications apportées

- **Interface** : Mise à jour dynamique de l'interface après chaque action effectuée sur une enquête, une preuve, une personne ou un rapport.
- **Controllers** : Adaptation des méthodes dans les controllers pour garantir que les modifications sont reflétées instantanément dans l'interface.

---

## Notifications

- **En tant qu’utilisateur**, je veux recevoir une notification de confirmation ou d’erreur après chaque action afin de savoir si l’opération a réussi.

### Modifications apportées

- **Interface** : Ajout de messages de confirmation et d’erreur dans l’interface, affichés après chaque action (ajout, suppression, mise à jour) pour informer l’utilisateur du succès ou de l’échec de l’opération.
- **Controllers** : Modification des méthodes dans les controllers pour retourner des messages appropriés de succès ou d’erreur.

---

## Ajustements graphiques

- **En tant qu’utilisateur**, je veux une interface claire et ergonomique afin de maximiser ma productivité lors de l’utilisation de l’application.

### Modifications apportées

- **Interface** : Amélioration de l’interface avec des boutons de navigation et des titres dynamiques adaptés aux différentes sections (Enquêtes, Preuves, Personnes, Rapports).
- **Style** : Uniformisation de la charte graphique avec des couleurs et des polices adaptées, visant à rendre l’application plus claire et ergonomique.

---

## Clarté du code

- **En tant que développeur**, je veux un code propre et lisible afin de faciliter la maintenance et les futures évolutions de l’application.

### Modifications apportées

- Refactoring des noms de variables et des méthodes pour améliorer la lisibilité. Respect des conventions PEP8 pour un code propre et facilement maintenable.
- Ajout de commentaires pour clarifier le rôle de certaines fonctions et méthodes dans le code.

---

## CI/CD

- **Pipeline CI configuré avec GitHub Actions** : Exécution des tests unitaires à chaque push sur la branche principale grâce à un pipeline CI configuré dans GitHub Actions, comme détaillé dans le fichier [`unittest.yml`](https://github.com/CianCode/Enqueteur-Pro/blob/main/.github/workflows/unitest.yml).

### Fichier de configuration du pipeline CI

```yaml
name: Run unit tests

on:
  push:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: 3.10

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run unit tests
        run: |
          python -m unittest discover -s src -p "test_*.py"

```

### Base de données

- **En tant que développeur**, je veux une base de données bien structurée afin de garantir une gestion efficace et fiable des enquêtes.

#### Modifications apportées

- La base de données utilise PostgreSQL et comporte les tables suivantes :
  - `Investigation`
  - `Evidence`
  - `Person`
  - `Report`
  - `TypeCrime`
  - `TypeEvidence`
  - `TypePersonne`


### Acquis d’apprentissage visés

- **PY1.2-OO - Orienté objet** : Utilisation du paradigme orienté objet avec une bonne séparation des responsabilités entre les classes.
- **PY1.3-clean-code - Respect de la PEP8** : Code propre, lisible et conforme aux bonnes pratiques Python.
- **PY1.7-GUI - Interface graphique** : Interface graphique intuitive et fonctionnelle avec la librairie Tkinter.
- **PROJ2-team - Implication collective** : Chaque membre de l’équipe a contribué aux différents aspects du projet.
- **PROJ3-git - Utilisation de Git pour le contrôle de versions** : Suivi des modifications avec Git et documentation des commits.
- **IMPLEM1-OO - Implémentation en accord avec les spécifications** : Les méthodes implémentées respectent les spécifications du cahier des charges.
- **IMPLEM2-excep - Lancement et gestion d’exceptions** : Gestion des exceptions dans les controllers et transmission des erreurs à l’interface.
- **PY2.3 - Fonctions lambda** : Utilisation de fonctions lambda dans les boutons de navigation de l’interface.
- **DEVOPS-4 - CI/CD** : Mise en place d’un pipeline CI pour l’exécution des tests unitaires.

Ce premier incrément fonctionnel constitue une base solide pour les futures itérations.