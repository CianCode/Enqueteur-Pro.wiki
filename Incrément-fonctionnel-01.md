# Application de Gestion d’Enquêtes Criminelles

## Description du projet

Ce projet vise à développer une application permettant aux enquêteurs de centraliser et organiser les informations relatives aux enquêtes criminelles. L'application offre les fonctionnalités suivantes :
- Suivi de l'évolution des enquêtes
- Collecte et analyse des preuves
- Gestion des personnes impliquées (suspects, témoins, victimes)
- Génération de rapports d'enquête

L’objectif principal est de fournir une solution intuitive et sécurisée, capable de traiter un grand volume d'informations tout en garantissant la confidentialité des données.

---

## Fonctionnalités principales

### 1. Gestion des Enquêtes
**Utilisateur : Enquêteur**  
Permet d'ajouter une nouvelle enquête et de consulter la liste des enquêtes (en cours et passées).  
**Modifications apportées :**
- **Base de données :** Ajout de la table `Investigation`
- **Controllers :** Classe `InvestigationController` pour les méthodes CRUD
- **Interface :** Section pour afficher la liste et les détails des enquêtes

### 2. Gestion des Preuves
**Utilisateurs : Enquêteur, Expert scientifique**  
Centralisation, analyse et ajout de commentaires sur les preuves.  
**Modifications apportées :**
- **Base de données :** Tables `Evidence` et `TypeEvidence`
- **Controllers :** Classe `EvidenceController` pour les méthodes CRUD
- **Interface :** Section pour gérer les preuves d'une enquête

### 3. Gestion des Personnes
**Utilisateurs : Enquêteur, Superviseur**  
Enregistrement et validation des informations sur les suspects, témoins et victimes.  
**Modifications apportées :**
- **Base de données :** Tables `Person`, `TypePersonne`, et `links_investigation_person`
- **Controllers :** Classe `PersonneController` pour les méthodes CRUD
- **Interface :** Section pour visualiser et gérer les personnes liées à une enquête

### 4. Gestion des Rapports
**Utilisateurs : Enquêteur, Superviseur**  
Génération et consultation de rapports pour documenter l'évolution des enquêtes.  
**Modifications apportées :**
- **Base de données :** Table `Report`
- **Controllers :** Classe `ReportController` pour les méthodes CRUD
- **Interface :** Section pour visualiser et ajouter des rapports

---

## Fonctionnalités supplémentaires

### Synchronisation de l’interface
Actualisation automatique des données après chaque action.  
**Modifications :**
- **Interface :** Mise à jour dynamique des données
- **Controllers :** Retour de messages de confirmation ou d'erreur

### Notifications
Affichage de messages après chaque action.  
**Modifications :**
- **Interface :** Ajout de notifications
- **Controllers :** Gestion des messages d'état

### Ajustements graphiques
Amélioration de l'ergonomie et de la clarté de l'interface.  
**Modifications :**
- Logo et boutons de navigation
- Uniformisation de la charte graphique

### Clarté du code
Refactoring pour améliorer la lisibilité et respecter les conventions PEP8.  
**Modifications :**
- Renommage des variables
- Ajout de commentaires explicatifs

---

## CI/CD
Automatisation des tests unitaires.  
**Modifications :**
- Pipeline CI avec GitHub Actions
- Fichier `.github/workflows/unittest.yml`

---

## Structure de la base de données

La base de données utilise **PostgreSQL** avec les tables suivantes :
- `Investigation`
- `Evidence`
- `Person`
- `Report`
- `TypeCrime`
- `TypeEvidence`
- `TypePersonne`

---

## Déploiement

Un fichier `setup.py` a été créé pour faciliter l'installation et l'exécution. La documentation inclut les instructions détaillées pour commencer.

---

## Acquis d’apprentissage visés

- **PY1.2-OO :** Utilisation du paradigme orienté objet
- **PY1.3-clean-code :** Respect de la PEP8
- **PY1.7-GUI :** Interface graphique avec Tkinter
- **PROJ2-team :** Collaboration en équipe
- **PROJ3-git :** Utilisation de Git
- **IMPLEM1-OO :** Implémentation conforme aux spécifications
- **IMPLEM2-excep :** Gestion des exceptions
- **PY2.3 :** Utilisation de fonctions lambda
- **DEVOPS-4 :** Mise en place d’un pipeline CI/CD

---

## Prochaines étapes

Ce premier incrément fonctionnel constitue une base solide pour les futures itérations.

