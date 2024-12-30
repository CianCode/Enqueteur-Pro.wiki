# Spécification de la classe DatabaseController [source](https://github.com/CianCode/Enqueteur-Pro/blob/main/src/controllers/database_controller.py)

## __init__()
* Preconditions:
 
Environment variables POSTGRES_PASSWORD, POSTGRES_USER, and POSTGRES_DB must be correctly configured.
* Postconditions:

Instance attributes (db_password, db_user, db_name, db_host, db_port, conn, and cursor) are initialized.

No database connection is established at this point.

* Raises:

KeyError: If any required environment variable is missing.
## connect()
* Preconditions:

Attributes db_user, db_password, db_name, db_host, and db_port must be valid and properly set.

No active connection should exist before calling this function.
* Postconditions:

A connection to the database is established.

Attributes conn and cursor are initialized.

* Raises:

psycopg2.OperationalError: If the connection fails due to invalid credentials, a non-existent database, or an unreachable server.

Exception: For any other unexpected error during the connection attempt.

## execute_query(query, params=None, fetch_results=False)
* Preconditions:

An active database connection must exist (conn and cursor must not be None).

The SQL query (query) must be a valid string.
* Postconditions:

The SQL query is executed.

Query results are returned if fetch_results is set to True.

Changes are committed to the database unless an error occurs.
* Raises:

psycopg2.ProgrammingError: If the SQL query is malformed or invalid.

psycopg2.InterfaceError: If the connection is lost during query execution.

Exception: For any other error during execution or commit.
## close_connection()
* Preconditions:

Either conn or cursor must be defined (active connection).
* Postconditions:

The database connection and cursor are closed cleanly.

Attributes conn and cursor are set to None.
* Raises:

psycopg2.InterfaceError: If an error occurs while closing the connection or cursor.
## get_version()
* Preconditions:

An active database connection must exist (conn and cursor must not be None).
* Postconditions:

The PostgreSQL server version is retrieved and returned as a result.
* Raises:

psycopg2.ProgrammingError: If the query to retrieve the version fails.

Exception: For any general error occurring during query execution.
