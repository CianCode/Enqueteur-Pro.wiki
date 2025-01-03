# Introduction
Voici les méthodes qui permettent de valider les spécifications qui se trouvent [ici](https://github.com/CianCode/Enqueteur-Pro/blob/main/test_evidence_controller.py).

Voici la classe concernées : [EnvidenceControlller](https://github.com/CianCode/Enqueteur-Pro/blob/main/src/controllers/evidence_controller.py)

# Tests Unitaires pour EvidenceController

Dans les tests ci-dessus, j’ai utilisé des objets simulés (mocks) pour tester le contrôleur de preuves (EvidenceController). Voici comment cette approche est appliquée et pourquoi elle est utile :

1. Isolation des dépendances : Grâce à l’utilisation de MagicMock, la connexion à la base de données est remplacée par un objet simulé. Cela permet d’exécuter les tests sans avoir besoin d’une base de données réelle, ce qui garantit une exécution rapide et fiable.

2. Simulation de scénarios spécifiques : Les tests permettent de simuler différents comportements. Par exemple, dans test_delete_nonexistent_evidence, la base de données simulée renvoie None pour tester la suppression d’une preuve inexistante. De même, les mises à jour avec des champs invalides ou inexistants sont testées sans interagir avec une base réelle.

3. Vérification des appels : À l’aide de assert_called_with et assert_not_called, les tests vérifient que les méthodes de la base de données sont bien appelées avec les bonnes requêtes SQL et les bons arguments. Cela garantit que les requêtes générées par le contrôleur respectent les attentes.

En utilisant cette méthode, on s'assure que le comportement du contrôleur est testé de manière rigoureuse et isolée, tout en couvrant divers cas d'utilisation comme la mise à jour de champs spécifiques, la suppression d'éléments, ou encore la gestion d'erreurs. Cette approche améliore la fiabilité et maintient la qualité du code.


***


| **Test**                                   | **État initial**                                                | **Paramètres**                             | **Valeur de retour**                     | **État final**                                                                                                     |
|-------------------------------------------|-----------------------------------------------------------------|--------------------------------------------|-------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| `test_delete_evidence`                     | Instance d'`EvidenceController` avec une base de données simulée | `id_evidence=1`                            | Aucun                                    | La méthode `execute_query` a été appelée avec la requête SQL correspondante pour supprimer une preuve.            |
| `test_update_evidence_with_description`    | Instance d'`EvidenceController` avec une base de données simulée | `id_evidence=1`, `description="..."`      | Aucun                                    | La méthode `execute_query` a été appelée avec la requête SQL correspondante pour mettre à jour la description.    |
| `test_update_evidence_with_both_fields`    | Instance d'`EvidenceController` avec une base de données simulée | `id_evidence=1`, `description="..."`, `type_evidence_id=2` | Aucun                                    | La méthode `execute_query` a été appelée avec la requête SQL correspondant à une mise à jour des deux champs.     |
| `test_delete_nonexistent_evidence`         | Instance d'`EvidenceController` avec une base de données simulée | `id_evidence=999`                          | Aucun (résultat simulé : `None`)         | La méthode `execute_query` a été appelée avec la requête SQL pour supprimer une preuve qui n'existe pas.          |
| `test_update_evidence_invalid_id`          | Instance d'`EvidenceController` avec une base de données simulée | `id_evidence=999`, `description="..."`     | Aucun (résultat simulé : `None`)         | La méthode `execute_query` a été appelée avec la requête SQL pour mettre à jour une preuve qui n'existe pas.      |
| `test_update_evidence_no_fields`           | Instance d'`EvidenceController` avec une base de données simulée | `id_evidence=1`, aucun autre paramètre     | Aucun                                    | La méthode `execute_query` n'a pas été appelée car aucun champ à mettre à jour n'a été fourni.                   |


# Bilan des tests pour `EvidenceController`

## 1. Vérification de la suppression des preuves
### Tests concernés
- `test_delete_evidence`
- `test_delete_nonexistent_evidence`

### Rôle
- S'assurer que la méthode `delete_evidence` génère correctement la requête SQL pour supprimer une preuve existante.
- Vérifier que le comportement reste cohérent lorsque l'identifiant de la preuve à supprimer n'existe pas dans la base de données.

### Bénéfices
- Ces tests valident que la suppression d'une preuve est bien gérée, peu importe si la preuve est valide ou inexistante, tout en garantissant l'intégrité des requêtes SQL.

---

## 2. Vérification de la mise à jour des preuves
### Tests concernés
- `test_update_evidence_with_description`
- `test_update_evidence_with_both_fields`
- `test_update_evidence_invalid_id`
- `test_update_evidence_no_fields`

### Rôle
- Vérifier que la méthode `update_evidence` construit correctement les requêtes SQL, que ce soit pour mettre à jour un seul champ ou plusieurs champs à la fois.
- Tester les cas limites, comme une mise à jour avec un identifiant invalide ou lorsqu'aucun champ à mettre à jour n'est fourni.
- Garantir que les requêtes sont correctement paramétrées pour éviter les injections SQL.

### Bénéfices
- Ces tests assurent que la mise à jour des preuves fonctionne correctement dans des scénarios variés, tout en respectant les règles de sécurité et en évitant les requêtes inutiles.

---

## 3. Vérification des cas limites et des erreurs
### Tests concernés
- `test_delete_nonexistent_evidence`
- `test_update_evidence_invalid_id`

### Rôle
- Vérifier que les erreurs, comme une tentative de mise à jour ou de suppression avec un identifiant invalide, sont gérées de manière cohérente.
- S'assurer que les requêtes SQL ne sont pas exécutées inutilement lorsque les données fournies sont incorrectes ou insuffisantes.

### Bénéfices
- Ces tests garantissent que le système reste stable et ne compromet pas l'intégrité des données, même en cas d'erreurs ou de paramètres invalides.

---

## 4. Ce que les tests unitaires ont permis globalement

### Fiabilité
- Les tests valident que les principales fonctionnalités, telles que la suppression et la mise à jour des preuves, fonctionnent correctement dans des scénarios réels et limites.

### Robustesse
- Ils s'assurent que les erreurs, comme les ID invalides ou inexistants, sont gérées avec élégance sans compromettre l'état de la base de données.

### Maintenabilité
- Les tests permettent d'apporter des modifications au code (ajout de nouvelles fonctionnalités ou refactoring) en toute sécurité grâce à une couverture complète et rapide des fonctionnalités existantes.

### Couverture
- L'ensemble des tests couvre les principales interactions du contrôleur avec la base de données : suppression, mise à jour, gestion des erreurs, et vérification de l'exactitude des requêtes SQL.

---

Grâce à ces tests, le contrôleur `EvidenceController` est validé comme étant fiable, robuste, et adapté à une utilisation dans des environnements de production. 🎯
