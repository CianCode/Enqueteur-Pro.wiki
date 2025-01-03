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
