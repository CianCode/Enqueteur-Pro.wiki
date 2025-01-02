# Introduction
Voici les méthodes qui permettent de valider les spécifications qui se trouvent [ici](https://github.com/CianCode/Enqueteur-Pro/blob/main/test_database_controller.py).

Voici la classe concernées : [DatabaseController](https://github.com/CianCode/Enqueteur-Pro/blob/main/src/controllers/database_controller.py)

# Tests Unitaire

### @patch

j'ai utilisé @patch avant chacun de mes tests étant donné qu'il  est utilisé pour remplacer temporairement un objet ou une fonction par un objet simulé (mock) durant l'exécution d'un test. Ensuite, il permet de : 

1. Isoler la logique : Les tests vérifient le comportement du code sans interagir réellement avec des ressources externes (comme une base de données).

2. Simuler des scénarios : On peut définir des comportements spécifiques pour les objets simulés, comme lever des exceptions ou renvoyer des valeurs spécifiques.

3. Vérifier les appels : Les mocks permettent de vérifier si des fonctions spécifiques ont été appelées avec les bons arguments.


| **Test**                     | **État initial**               | **Paramètres**                 | **Valeur de retour**          | **État final**                                                                 |
|------------------------------|--------------------------------|--------------------------------|--------------------------------|-------------------------------------------------------------------------------|
| `test_connect_success`       | `conn=None`, `cursor=None`    | Aucun                         | none                        | `conn` et `cursor` contiennent des objets simulés. Mock `connect` appelé.     |
| `test_connect_failure`       | `conn=None`, `cursor=None`    | Aucun                         | Exception levée               | `conn` et `cursor` restent `None`. Mock `connect` a levé une exception.      |
| `test_execute_query_success` | Connexion et curseur simulés  | Requête SQL : `SELECT *...`    | none                        | Curseur simulé a exécuté la requête.                                         |
| `test_execute_query_fetch_results` | Connexion et curseur simulés | Requête SQL : `SELECT...`       | Résultats : `[("version",)]`   | Curseur simulé a exécuté la requête et récupéré les résultats.               |
| `test_close_connection`      | Connexion et curseur simulés  | Aucun                         | none                        | Les méthodes `close` de la connexion et du curseur simulés ont été appelées. |

# Bilan des tests

## 1. Vérification de la connexion à la base de données
### Tests concernés
- `test_connect_success`
- `test_connect_failure`

### Rôle
- Assurer que la méthode `connect` fonctionne correctement dans des scénarios normaux et exceptionnels.
- Valider que les attributs `conn` et `cursor` sont correctement initialisés après une connexion réussie.
- Gérer les exceptions lorsque la connexion échoue (par exemple, mot de passe ou utilisateur incorrect).

### Bénéfices
Ces tests garantissent que la classe peut établir une connexion fiable à la base de données et réagit de manière appropriée en cas d'échec.

---

## 2. Vérification de l'exécution des requêtes SQL
### Tests concernés
- `test_execute_query_success`
- `test_execute_query_fetch_results`

### Rôle
- S'assurer que la méthode `execute_query` exécute correctement une requête SQL.
- Vérifier que les résultats sont correctement récupérés lorsque `fetch_results=True`.
- Tester les paramètres facultatifs comme `params` pour sécuriser les requêtes SQL.

### Bénéfices
Ces tests valident la capacité de la classe à exécuter des requêtes SQL, à récupérer les résultats attendus et à gérer les erreurs SQL en utilisant correctement le `rollback`.

---

## 3. Vérification de la fermeture de la connexion
### Test concerné
- `test_close_connection`

### Rôle
- S'assurer que la méthode `close_connection` ferme correctement le curseur et la connexion.
- Vérifier que cette méthode ne génère pas d'erreurs, même si les connexions ou curseurs ne sont pas initialisés.

### Bénéfices
Les tests garantissent que les ressources de la base de données sont libérées correctement, ce qui est crucial pour éviter les fuites de connexion dans des applications à forte charge.

---

## 4. Vérification des cas limites et des erreurs
### Tests concernés
- `test_connect_failure`
- `test_execute_query_success` (en cas d'erreur SQL)

### Rôle
- Vérifier que les exceptions sont levées correctement.
- S'assurer que les erreurs ne laissent pas la connexion dans un état incohérent.

### Bénéfices
Ces tests valident la capacité de la classe à gérer les erreurs avec élégance, garantissant que l'application reste stable même en cas de problème.

---

## Ce que les tests unitaires ont permis globalement
1. **Fiabilité** : Validation du fonctionnement correct dans des conditions normales et exceptionnelles.
2. **Robustesse** : Vérification de la gestion des erreurs, notamment lors de la connexion et des requêtes SQL.
3. **Maintenabilité** : Les tests permettent de modifier le code en toute sécurité grâce à une vérification rapide des changements (refactoring).
4. **Couverture** : Tests des principales fonctionnalités, comme la connexion, l'exécution de requêtes, la récupération de résultats, et la fermeture des ressources.

---

