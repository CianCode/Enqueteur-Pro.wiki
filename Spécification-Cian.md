# Spec : `PersonneController`

La classe **`PersonneController`** gère les opérations liées aux personnes (suspects, témoins, etc.) dans le cadre des enquêtes. Elle utilise la classe `DatabaseController` pour interagir avec la base de données.

---

## Méthodes

### 1. `add_person`

Ajoute une personne (suspect, témoin) dans la base de données.

**Paramètres**  
| Nom               | Type   | Description                                                                 |
|--------------------|--------|-----------------------------------------------------------------------------|
| `first_name`       | `str`  | Prénom de la personne.                                                     |
| `last_name`        | `str`  | Nom de famille de la personne.                                             |
| `description`      | `str`  | Description détaillée de la personne.                                      |
| `alibi`            | `str`  | Alibi fourni par la personne.                                              |
| `type_personne_id` | `int`  | Identifiant du type de personne (suspect, témoin, etc.).                   |

**Préconditions**  
- Tous les paramètres doivent être valides et non `None`.
- Le champ `type_personne_id` doit exister dans la table `TypePersonne`.

**Postconditions**  
- Une nouvelle personne est ajoutée dans la table `Person`.
- L'ID de la nouvelle personne est retourné.

---

### 2. `delete_person`

Supprime une personne en fonction de son identifiant.

**Paramètres**  
| Nom         | Type   | Description                                     |
|-------------|--------|-------------------------------------------------|
| `person_id` | `int`  | Identifiant de la personne à supprimer.         |

**Préconditions**  
- `person_id` doit exister dans la table `Person`.

**Postconditions**  
- La personne correspondant à l'ID fourni est supprimée de la base de données si elle existe.

---

### 3. `list_people_for_investigation`

Liste toutes les personnes (suspects, témoins, etc.) associées à une enquête spécifique.

**Paramètres**  
| Nom                | Type   | Description                                         |
|---------------------|--------|-----------------------------------------------------|
| `investigation_id`  | `int`  | Identifiant de l'enquête pour laquelle lister les personnes. |

**Préconditions**  
- `investigation_id` doit exister dans la table `Investigation`.
- Les relations entre `Person`, `TypePersonne` et `Report` doivent être correctement configurées.

**Postconditions**  
- Une liste des personnes associées à l'enquête est retournée.  
  Chaque personne inclut son prénom, son nom, et son type (suspect, témoin, etc.).

---

### 4. `update_person`

Met à jour les informations d'une personne dans la base de données.

**Paramètres**  
| Nom               | Type    | Description                                                             |
|--------------------|---------|-------------------------------------------------------------------------|
| `person_id`        | `int`   | Identifiant de la personne à mettre à jour.                             |
| `first_name`       | `str`   | (Optionnel) Nouveau prénom de la personne.                              |
| `last_name`        | `str`   | (Optionnel) Nouveau nom de famille de la personne.                      |
| `description`      | `str`   | (Optionnel) Nouvelle description de la personne.                        |
| `alibi`            | `str`   | (Optionnel) Nouvel alibi de la personne.                                |
| `type_personne_id` | `int`   | (Optionnel) Nouvel identifiant du type de personne.                     |

**Préconditions**  
- `person_id` doit exister dans la table `Person`.
- Les champs fournis pour mise à jour doivent être valides.

**Postconditions**  
- Les informations de la personne sont mises à jour dans la base de données pour les champs spécifiés.

---

## Notes

- Toutes les méthodes s'appuient sur la classe `DatabaseController` pour exécuter des requêtes SQL.
- Les paramètres sont protégés contre les injections SQL grâce à l'utilisation de requêtes paramétrées.
- Les tables suivantes sont utilisées dans les opérations :  
  - `Person`  
  - `TypePersonne`  
  - `Report`  
  - `Investigation`
