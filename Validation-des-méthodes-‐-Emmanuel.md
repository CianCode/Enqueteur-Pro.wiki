# Introduction

Voici les méthodes qui permettent de valider les spécifications qui se trouvent [ici](https://github.com/CianCode/Enqueteur-Pro/blob/main/test_investigation_controller.py).

Voici la classe concernée : [InvestigationController](https://github.com/CianCode/Enqueteur-Pro/blob/main/src/controllers/investigation_controller.py)

# Tests Unitaire

### @patch

J'ai utilisé @patch avant chacun de mes tests étant donné qu'il est utilisé pour remplacer temporairement un objet ou une fonction par un objet simulé (mock) durant l'exécution d'un test. Ensuite, il permet de :

1. **Isoler la logique** : Les tests vérifient le comportement du code sans interagir réellement avec des ressources externes (comme une base de données).

2. **Simuler des scénarios** : On peut définir des comportements spécifiques pour les objets simulés, comme lever des exceptions ou renvoyer des valeurs spécifiques.

3. **Vérifier les appels** : Les mocks permettent de vérifier si des fonctions spécifiques ont été appelées avec les bons arguments.

| **Test**                             | **État initial**                        | **Paramètres**                    | **Valeur de retour**               | **État final**                                                                   |
|--------------------------------------|----------------------------------------|----------------------------------|-----------------------------------|----------------------------------------------------------------------------------|
| `test_delete_investigation`          | Investigation existe                   | `investigation_id=1`             | None                               | L’investigation est supprimée                                                   |
| `test_list_investigations`           | DB contient des investigations         | Aucun                            | [(1, "Investigation 1", "open")]  | La liste des investigations est retournée                                       |
| `test_get_investigation_by_id`       | Investigation existe                   | `investigation_id=1`             | (1, "Investigation 1", "open")    | L’investigation correspondante est retournée                                    |
| `test_list_investigation_for_reports`| Rapports existent pour l’investigation | `investigation_id=1`             | [(1, "Report 1", "2025-01-01")]   | La liste des rapports est retournée                                             |
| `test_get_crime_type_label`          | Type de crime existe                  | `type_crime_id=1`                | "Robbery"                         | Le label du type de crime est retourné                                          |

# Bilan des tests

## 1. Vérification de l'ajout d'une investigation

### Tests concernés
- `test_add_investigation_success`
- `test_add_investigation_failure`

### Rôle
- Vérifier que la méthode `add_investigation` insère correctement une nouvelle investigation dans la base de données.
- S’assurer que la méthode retourne l’ID de l’investigation insérée en cas de succès.
- Gérer les cas d’échec lors de l’insertion (erreurs de connexion ou erreurs SQL).

### Bénéfices
Ces tests garantissent que les investigations peuvent être ajoutées de manière fiable à la base de données et que le système réagit correctement en cas d’échec.

---

## 2. Vérification de la suppression d'une investigation

### Tests concernés
- `test_delete_investigation`

### Rôle
- S’assurer que la méthode `delete_investigation` supprime correctement une investigation en fonction de son ID.
- Vérifier que l’exécution de la requête SQL de suppression ne génère pas d’erreur.

### Bénéfices
Ces tests assurent que les données obsolètes peuvent être supprimées de la base de données de manière sécurisée.

---

## 3. Vérification de la récupération des investigations

### Tests concernés
- `test_list_investigations`
- `test_get_investigation_by_id`

### Rôle
- S’assurer que la méthode `list_investigations` retourne toutes les investigations sous forme de liste.
- Vérifier que la méthode `get_investigation_by_id` retourne les détails d’une investigation spécifique.

### Bénéfices
Ces tests garantissent que les utilisateurs peuvent consulter les investigations existantes avec les détails corrects.

---

## 4. Vérification de l'association des rapports à une investigation

### Tests concernés
- `test_list_investigation_for_reports`

### Rôle
- S’assurer que la méthode `list_investigation_for_reports` retourne la liste des rapports associés à une investigation.

### Bénéfices
Ces tests assurent une bonne récupération des rapports liés, ce qui est essentiel pour le suivi des investigations.

---

## 5. Vérification de l'association des personnes à une investigation

### Tests concernés
- `test_list_investigation_for_people`

### Rôle
- S’assurer que la méthode retourne correctement les personnes liées à une investigation (suspects, témoins).

### Bénéfices
Ces tests garantissent que les relations entre les investigations et les personnes impliquées sont correctement gérées.

---

## 6. Vérification de l'association des preuves à une investigation

### Tests concernés
- `test_list_investigation_for_evidences`

### Rôle
- Vérifier que la méthode retourne la liste des preuves associées à une investigation.

### Bénéfices
Ces tests valident la bonne gestion des preuves, élément clé d’une enquête.

---

## 7. Vérification de la mise à jour d'une investigation

### Tests concernés
- `test_update_investigation`

### Rôle
- S’assurer que la méthode met à jour les champs fournis pour une investigation spécifique.
- Vérifier que seuls les champs spécifiés sont modifiés.

### Bénéfices
Ces tests assurent la mise à jour partielle ou complète des données d’une investigation, garantissant une gestion flexible et efficace.

---

## Ce que les tests unitaires ont permis globalement

1. **Fiabilité** : Validation du bon fonctionnement des méthodes principales dans des scénarios normaux et d’erreur.
2. **Robustesse** : Vérification de la gestion des erreurs, notamment lors des opérations d’insertion, de mise à jour et de suppression.
3. **Maintenabilité** : Les tests permettent d’effectuer des modifications ou des refactorings en toute sécurité grâce à une vérification rapide des changements.
4. **Couverture** : Tests des principales fonctionnalités, comme l’ajout, la suppression, la mise à jour et la récupération des investigations, des rapports, des personnes et des preuves.
