 Spécification de la classe `DatabaseApp`

 `__init__(self, root)`
- **Préconditions** :  
  - `root` est une instance valide de `tk.Tk` ou `tk.Toplevel`.
- **Postconditions** :  
  - Initialise les composants graphiques de l'application.
  - Configure la fenêtre principale et les frames.
  - Associe les événements de navigation et prépare le contrôleur pour gérer les données.

---

 `create_empty_frame(self, title)`
- **Préconditions** :  
  - `title` est une chaîne non vide.
- **Postconditions** :  
  - Crée et retourne un frame avec un titre correspondant.


---

 `show_frame(self, frame_name)`
- **Préconditions** :  
  - `frame_name` est une clé existante dans `self.frames`.
- **Postconditions** :  
  - Affiche la frame correspondante et masque les autres.

---

 `show_enquete(self)`
- **Préconditions** :  
  - Aucune.
- **Postconditions** :  
  - Affiche la frame des enquêtes.


---

 `show_personne(self)`
- **Préconditions** :  
  - Aucune.
- **Postconditions** :  
  - Affiche la frame des personnes.

---

 `show_rapport(self)`
- **Préconditions** :  
  - Aucune.
- **Postconditions** :  
  - Affiche la frame des rapports.


---

 `show_evidences(self)`
- **Préconditions** :  
  - Aucune.
- **Postconditions** :  
  - Affiche la frame des évidences.


---

 `create_investigation_frame(self)`
- **Préconditions** :  
  - Aucune.
- **Postconditions** :  
  - Crée et retourne une frame pour afficher la liste des enquêtes.


---

 `load_investigations(self, tree)`
- **Préconditions** :  
  - `tree` est une instance valide de `ttk.Treeview`.
- **Postconditions** :  
  - Charge les données des enquêtes dans le tableau.


---

 `create_horizontal_sub_container(self, parent, title, investigation_id)`
- **Préconditions** :  
  - `parent` est un widget tkinter valide.
  - `title` est une chaîne non vide.
  - `investigation_id` est un identifiant valide pour une enquête.
- **Postconditions** :  
  - Crée un sous-conteneur horizontal avec le titre et les données associées.


---

 `populate_people_list(self, container, investigation_id)`
- **Préconditions** :  
  - `container` est un widget tkinter valide.
  - `investigation_id` est un identifiant valide pour une enquête.
- **Postconditions** :  
  - Ajoute les personnes associées à l'enquête dans le conteneur.


---

 `populate_evidence_list(self, container, investigation_id)`
- **Préconditions** :  
  - `container` est un widget tkinter valide.
  - `investigation_id` est un identifiant valide pour une enquête.
- **Postconditions** :  
  - Ajoute les évidences associées à l'enquête dans le conteneur.


---

 `create_detail_frame(self)`
- **Préconditions** :  
  - Aucune.
- **Postconditions** :  
  - Crée et retourne une frame pour afficher les détails d'une enquête sélectionnée.

---

 `on_investigation_click(self, event, tree)`
- **Préconditions** :  
  - `event` est un événement tkinter valide.
  - `tree` est une instance valide de `ttk.Treeview`.
- **Postconditions** :  
  - Affiche les détails de l'enquête sélectionnée dans la frame correspondante.


---

 `update_detail_frame(self, investigation_id)`
- **Préconditions** :  
  - `investigation_id` est un identifiant valide pour une enquête.
- **Postconditions** :  
  - Met à jour les conteneurs de détails avec les données de l'enquête.
# info du prof
mettre une description de chaque spec 
+ les pre ne soit pas que des paramettre + pas que des return dans les post

