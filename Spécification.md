# Spécification des 5 fonctions principales de `InvestigationController`

## **1. `add_investigation(name, type_crime_id, status, date_open, date_close=None)`**

### **Description**  
Ajoute une nouvelle enquête dans la base de données.

### **Paramètres**
| Nom            | Type   | Description                                                |
|----------------|--------|------------------------------------------------------------|
| `name`         | `str`  | Nom de l'enquête.                                          |
| `type_crime_id`| `int`  | Identifiant du type de crime associé.                      |
| `status`       | `str`  | Statut de l'enquête (`"open"` ou `"closed"`).              |
| `date_open`    | `date` | Date d'ouverture de l'enquête.                             |
| `date_close`   | `date` | (Optionnel) Date de clôture de l'enquête.                  |

### **Préconditions**
- `name` ne doit pas être vide.  
- `type_crime_id` doit exister dans la table `TypeCrime`.  
- `status` doit être soit `"open"` soit `"closed"`.  
- `date_open` doit être une date valide.

### **Postconditions**
- Une nouvelle enquête est insérée dans la base de données.  
- Retourne l'ID de l'enquête nouvellement créée si l'insertion réussit, sinon retourne `None`.

---

## **2. `delete_investigation(investigation_id)`**

### **Description**  
Supprime une enquête en fonction de son identifiant.

### **Paramètres**
| Nom               | Type   | Description                               |
|-------------------|--------|-------------------------------------------|
| `investigation_id`| `int`  | Identifiant de l'enquête à supprimer.      |

### **Préconditions**
- `investigation_id` doit exister dans la table `Investigation`.

### **Postconditions**
- L'enquête correspondant à l'ID fourni est supprimée de la base de données si elle existe.

---

## **3. `update_investigation(investigation_id, name=None, type_crime_id=None, status=None, date_open=None, date_close=None)`**

### **Description**  
Met à jour les détails d'une enquête existante.

### **Paramètres**
| Nom               | Type   | Description                                              |
|-------------------|--------|----------------------------------------------------------|
| `investigation_id`| `int`  | Identifiant de l'enquête à mettre à jour.                |
| `name`            | `str`  | (Optionnel) Nouveau nom de l'enquête.                    |
| `type_crime_id`   | `int`  | (Optionnel) Nouvel identifiant de type de crime.         |
| `status`          | `str`  | (Optionnel) Nouveau statut de l'enquête.                 |
| `date_open`       | `date` | (Optionnel) Nouvelle date d'ouverture.                  |
| `date_close`      | `date` | (Optionnel) Nouvelle date de clôture.                   |

### **Préconditions**
- `investigation_id` doit exister dans la table `Investigation`.  
- Les champs à mettre à jour doivent respecter les mêmes contraintes que lors de l'ajout d'une enquête.

### **Postconditions**
- Met à jour les champs spécifiés de l'enquête dans la base de données.  
- Si aucune information n’est fournie, aucune mise à jour n’est effectuée.

---

## **4. `list_investigations()`**

### **Description**  
Récupère la liste de toutes les enquêtes présentes dans la base de données.

### **Paramètres**  
Aucun.

### **Préconditions**
- La connexion à la base de données doit être établie.

### **Postconditions**
- Retourne une liste contenant toutes les enquêtes sous forme de tuples.  
- Retourne une liste vide si aucune enquête n'existe.

---

## **5. `get_investigation_by_id(investigation_id)`**

### **Description**  
Récupère les détails d'une enquête spécifique à partir de son identifiant.

### **Paramètres**
| Nom               | Type   | Description                                |
|-------------------|--------|--------------------------------------------|
| `investigation_id`| `int`  | Identifiant de l'enquête à récupérer.       |

### **Préconditions**
- `investigation_id` doit exister dans la table `Investigation`.

### **Postconditions**
- Retourne un tuple contenant les détails de l'enquête si elle existe.  
- Retourne `None` si aucune enquête ne correspond à l'ID fourni.
