 Spécification de la classe `DatabaseController`

 `__init__(self)`
- **Préconditions** :
  - Les variables d'environnement `POSTGRES_PASSWORD`, `POSTGRES_USER` et `POSTGRES_DB` doivent être configurées.
- **Postconditions** :
  - Initialise les attributs pour se connecter à une base de données PostgreSQL.
  - Configure l'hôte, le port et les informations d'identification de la base de données.
- **Raises** :
  - Aucune exception explicitement levée.

---

 `connect(self)`
- **Préconditions** :
  - Les attributs `db_user`, `db_password`, `db_name`, `db_host` et `db_port` doivent être valides.
- **Postconditions** :
  - Établit une connexion à la base de données et crée un curseur.
- **Raises** :
  - `psycopg2.OperationalError` si la connexion à la base de données échoue.
  - `psycopg2.DatabaseError` pour d'autres erreurs liées à la base de données.

---

 `execute_query(self, query, params=None, fetch_results=False)`
- **Préconditions** :
  - Une connexion active à la base de données doit exister.
  - `query` est une chaîne SQL valide.
  - `params` est une liste, un tuple ou `None`.
- **Postconditions** :
  - Exécute la requête SQL et retourne les résultats si `fetch_results` est `True`.
  - Les modifications sont validées si aucune exception n'est levée.
- **Raises** :
  - `psycopg2.ProgrammingError` si la requête SQL est incorrecte.
  - `psycopg2.DataError` si des données invalides sont fournies.
  - `psycopg2.IntegrityError` pour des violations d'intégrité (par exemple, clé primaire dupliquée).
  - `psycopg2.DatabaseError` pour d'autres erreurs liées à la base de données.

---

 `close_connection(self)`
- **Préconditions** :
  - Une connexion à la base de données doit avoir été établie.
- **Postconditions** :
  - Ferme la connexion et le curseur associés à la base de données.
- **Raises** :
  - Aucune exception explicitement levée.

---

 `get_version(self)`
- **Préconditions** :
  - Une connexion active à la base de données doit exister.
- **Postconditions** :
  - Retourne la version du serveur PostgreSQL.
- **Raises** :
  - `psycopg2.DatabaseError` si la requête échoue.

